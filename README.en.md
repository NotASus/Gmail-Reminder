# Instructions for Setting Up the Gmail Reminder

This document explains how to import and configure the `Gmail reminder.json` file in n8n.

## 1. Purpose of the Workflow

The workflow periodically checks Gmail messages and performs the following actions:

1. Detects whether an email comes from a specific sender.
2. Classifies other emails as `importante` or `no_importante`.
3. Saves important emails in a data table with the status `pendiente`.
4. Sends a Telegram alert when an important email is registered.
5. Periodically checks whether pending emails have received a reply.
6. Sends up to five email reminders.
7. Marks the email as `abandonado` after the fifth reminder.
8. Marks an email as `resuelto` when a reply is detected.

## 2. Prerequisites

You need to have the following configured:

- An active n8n instance.
- A Gmail account with OAuth2 access.
- A language model provider compatible with the `Text Classifier` node: Ollama, Anthropic Claude, Google Gemini, OpenAI GPT, or another provider available in your n8n version.
- A Telegram bot and its token.
- An n8n data table named `Pendientes`.
- Permission to create and run workflows.

## 3. Create the Data Table

Before importing the file, create a table named `Pendientes`.

Add the following columns:

| Column | Type | Description |
|---|---|---|
| `threadId` | Text | Gmail thread identifier |
| `asunto` | Text | Email subject |
| `remitente` | Text | Sender email address |
| `fecha_ms` | Number | Email date in milliseconds |
| `recordatorios` | Number | Number of reminders sent |
| `estado` | Text | `pendiente`, `resuelto`, or `abandonado` |

The identifier in the JSON file belongs to the exported workflow. During import, replace it with the actual identifier of your `Pendientes` table.

## 4. Import the Workflow

1. Open n8n.
2. Open the workflows menu.
3. Select **Import from File**.
4. Choose `Gmail reminder.json`.
5. Save the workflow with a recognizable name.
6. Leave the workflow disabled while you complete the configuration.

## 5. Configure Credentials

### Gmail

In the nodes that use Gmail:

- `Gmail Trigger`
- `Get a thread`

Select or create a Gmail OAuth2 credential and authorize the correct account.

### AI Provider

The `Text Classifier` node requires a language model connected to its AI model input. The file includes an `Ollama Chat Model` node as an example, but you can keep it or replace it with another compatible provider.

#### Using Ollama

1. Keep the `Ollama Chat Model` node.
2. Configure the Ollama connection and credentials in n8n.
3. Select a model that is installed and available for that instance.
4. Make sure Ollama is accessible from the environment where n8n is running. If n8n is running in Docker, the Ollama address must be accessible from the container.
5. Verify that the node's AI model output is connected to the `Text Classifier` node's AI model input.

#### Using Claude, Gemini, GPT, or Another Provider

1. In n8n, add the chat/model node corresponding to the provider, for example `Anthropic Chat Model` for Claude, `Google Gemini Chat Model` for Gemini, or `OpenAI Chat Model` for GPT. The exact names and available providers may vary by n8n version.
2. Configure the provider credentials in n8n. Use a valid API key and save it as a credential; do not write it directly in the workflow.
3. Select an available model in your account that is compatible with the `Text Classifier` node.
4. Disconnect or remove `Ollama Chat Model` if you no longer plan to use it.
5. Connect the new node's AI model output to the `Text Classifier` node's AI model input.
6. Run a test and confirm that the classifier returns one of the configured categories: `importante` or `no_importante`.

Do not connect multiple models at the same time unless you have intentionally configured that logic. If the provider does not appear in the node list, check the n8n version and installed integrations.

### Telegram

In the Telegram nodes:

- `Send a text message`
- `Send a text message1`
- `Ultimo aviso de recordatorio`

Select the Telegram bot credential and replace the `chatId` with the identifier for your conversation or channel.

## 6. Adjust the Workflow Rules

### Special Sender

The `If` node compares the sender address with `example@gmail.com`, which is only a sample value. Replace it with the address you want to treat as special.

The initial condition checks the address of the incoming email. In the `If` node, you can add more conditions and choose how to combine them:

- Use `AND` so that all conditions must be met.
- Use `OR` so that only one condition needs to be met.

Emails that match this rule follow a different route from the general classification.

### Classification

The `Text Classifier` node uses the following categories:

- `importante`: emails that should receive a reply.
- `no_importante`: spam, social networks, and other low-priority emails.

You can modify the names and descriptions of these categories according to your needs.

Emails classified as `no_importante` are not saved as pending or assigned a label; that route ends without any additional action.

### Review Frequency

The workflow currently has two time-based triggers:

- The `Gmail Trigger` checks Gmail every minute.
- The `Schedule Trigger` is configured in seconds and retrieves pending emails.

Review both frequencies and set reasonable intervals to avoid unnecessary usage or API limits.

## 7. Review the Workflow

The main flow connects as follows:

```text
Gmail Trigger
  -> If
  -> (example sender) Insert row -> Send a text message1
  -> (other senders) Text Classifier
       -> importante: Insert row -> Send a text message1
       -> no_importante: no additional action
```

The scheduled flow works as follows:

```text
Schedule Trigger
  -> Get pending emails
  -> Iterate through each email
  -> Get Gmail thread
  -> Check whether it remains pending
  -> Detect whether it reached five reminders
  -> Resolve, update, or abandon
```

Possible states:

- `pendiente`: the email still requires a reply.
- `resuelto`: the email received a reply and no longer needs follow-up.
- `abandonado`: five reminders were sent without a reply.

## 8. Test Before Activating

Run a manual execution and verify:

1. That Gmail can detect a new email.
2. That the classifier returns a valid category.
3. That a row is inserted in `Pendientes`.
4. That the row contains the correct `threadId`, subject, sender, and status.
5. That Telegram receives the message.
6. That the scheduled trigger finds pending emails.
7. That a reply marks the email as `resuelto`.
8. That five reminders change the status to `abandonado`.

Do not activate the workflow until you complete these tests.

## 9. Activate the Workflow

When all tests are successful:

1. Save the workflow.
2. Verify that all credentials are configured.
3. Confirm that the Telegram `chatId` is correct.
4. Activate the workflow from n8n.

## 10. Normal Operation

When the workflow is active:

- Important emails appear with the status `pendiente`.
- Telegram bot messages show the email and reminder number.
- After five reminders, the workflow marks the email as `abandonado`.
- A detected reply changes the status to `resuelto`.
- Low-priority emails are not saved as pending or assigned a label.

## 11. Troubleshooting

### Gmail Does Not Detect Emails

- Check the OAuth2 authorization.
- Confirm that the trigger is active.
- Verify the configured frequency.
- Review the Gmail read permissions.

### The AI Node or Classifier Returns Errors

- Confirm that the provider credentials are valid and selected in the model node.
- Check that the selected model is available for your account or installed in the case of Ollama.
- Verify that the chat model is connected to the AI input of the `Text Classifier` node.
- For Ollama, confirm that the service is accessible from n8n and that the model is downloaded.
- For providers such as Claude, Gemini, or GPT, review API access, usage limits, and availability of the selected model.

### Telegram Does Not Receive Messages

- Confirm that the bot token is valid.
- Review the `chatId`.
- Check that the bot can send messages to that conversation.

### Rows Are Not Created in the Table

- Check that the `Pendientes` table exists.
- Confirm that the column names match exactly.
- Select the table again in each `Data Table` node.

### Replies Do Not Mark the Email as Resolved

- Check that `threadId` is preserved in all operations.
- Verify that the thread can be retrieved with Gmail.
- Review the condition in the `continuar correo` node.

## 12. Security

- Do not share the exported file if it contains credentials or private identifiers.
- Do not publish the `chatId` or account identifiers.
- Use credentials managed by n8n instead of writing keys directly in expressions.
- Back up the workflow before modifying the rules.
