# 💬 Chat with Google Sheet Using AI

An n8n workflow that enables natural language conversations with Google Sheets data using OpenAI's GPT. Ask questions about your sheet data in plain English and get instant answers.

---

## 🎯 Project Overview

This n8n workflow creates an intelligent chatbot that can query Google Sheets using natural language. It uses an AI agent with custom tools to understand your questions and extract relevant data from your spreadsheet.

**How it works:**
- User asks a question in chat
- AI agent analyzes the question
- Tools query Google Sheet for relevant data
- AI returns natural language answer

---

## 🔧 Features

✅ **Natural Language Queries** - Ask questions in plain English  
✅ **Google Sheets Integration** - Connect any Google Sheet  
✅ **AI-Powered Agent** - Uses OpenAI GPT-3.5-turbo  
✅ **Custom Tools** - 3 specialized tools for data retrieval  
✅ **Chat Interface** - Interactive conversation with your data  
✅ **Real-time Responses** - Instant answers from your sheet  

---

## 📊 How It Works

### Three Custom Tools:

1. **List Columns Tool**
   - Returns all column names in your sheet
   - Helps AI understand available data
   - Called first to explore sheet structure

2. **Get Customer Tool**
   - Retrieves all data for a specific row
   - Input: row number
   - Output: JSON object with all columns and values

3. **Column Values Tool**
   - Gets specific column values for all rows
   - Input: column name
   - Output: Array of customer data with values

---

## 🚀 Quick Start

### Prerequisites
- n8n account (self-hosted or cloud)
- Google Sheets API enabled
- OpenAI API key
- A Google Sheet with customer/data

### Setup Steps

1. **Import the Workflow**
   - Copy the JSON file
   - Go to n8n dashboard
   - Create new workflow
   - Paste JSON content
   - Import workflow

2. **Connect Credentials**
   - Add Google Sheets OAuth2 credentials
   - Add OpenAI API key
   - Authenticate both services

3. **Update Google Sheet URL**
   - Find "Set Google Sheet URL" node
   - Replace with your sheet URL:
   ```
   https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/edit
   ```

4. **Test the Workflow**
   - Click "Chat" button
   - Ask: "Which is our biggest customer?"
   - Get instant answer from your data

---

## 🧠 AI Agent Details

**Model:** GPT-3.5-turbo  
**Agent Type:** ReAct Agent  
**Temperature:** 0 (deterministic responses)  

**How the agent works:**
1. Receives user question
2. Calls `list_columns` tool first
3. Analyzes question and available columns
4. Calls appropriate tools (get_customer or column_values)
5. Processes data and returns natural answer

---

## 💡 Example Queries

✅ "Which is our biggest customer?"  
✅ "Show me all customers in New York"  
✅ "Who has the highest revenue?"  
✅ "List all active customers"  
✅ "What's the total sales amount?"  
✅ "Which customers bought in the last month?"  

---

## 📁 Workflow Structure

```
Main Workflow:
├── Chat Trigger (user input)
├── AI Agent (process query)
│   └── OpenAI Chat Model
│   └── 3 Custom Tools
│       ├── List Columns Tool
│       ├── Get Customer Tool
│       └── Column Values Tool
└── Sub-workflow (data retrieval)
    ├── Google Sheets connection
    ├── Data processing
    └── Response formatting
```

---

## 🔐 Required Credentials

1. **Google Sheets OAuth2**
   - Authenticates sheet access
   - Allows read operations
   - Securely manages permissions

2. **OpenAI API**
   - Powers the AI agent
   - Processes natural language
   - Generates responses

---

## ⚙️ Customization

### Change Google Sheet
- Edit "Set Google Sheet URL" node
- Paste your sheet URL
- Workflow auto-detects columns

### Modify AI Behavior
- Edit "AI Agent" node
- Change temperature (0 = deterministic, 1 = creative)
- Adjust suffix prompt for different behavior

### Add More Tools
- Create additional tools in sub-workflow
- Register tools with AI agent
- Expand data query capabilities

---

## 🎓 Technologies Used

- **n8n** - Workflow automation platform
- **OpenAI** - GPT-3.5-turbo language model
- **Google Sheets** - Data source
- **LangChain** - AI agent framework

---

## 📖 How to Export/Share

1. Click "Export" in n8n
2. Copy generated JSON
3. Share with others
4. They can import into their n8n instance
5. Customize with their Google Sheet URL and API keys

---

## 🐛 Troubleshooting

**Issue: Sheet data not loading**
- Check Google Sheets URL is correct
- Verify OAuth2 credentials are fresh
- Ensure sheet has data in proper format

**Issue: AI not responding**
- Verify OpenAI API key is valid
- Check API quota/usage
- Test simple queries first

**Issue: Column names not recognized**
- Sheet headers must be in first row
- Ensure no special characters in headers
- Verify sheet is publicly accessible

---

## 💡 Tips & Best Practices

1. **Structure Your Data**
   - Use clear column headers
   - Keep data in standard format
   - Avoid merged cells

2. **Ask Clear Questions**
   - Be specific in queries
   - Mention column names when relevant
   - Ask one question at a time

3. **Monitor Usage**
   - OpenAI charges per API call
   - Each query costs tokens
   - Monitor API usage regularly

---

## 📝 Author

**Furqan** | AI Engineer & Lead AI Trainer  
Saylani Welfare International Trust (SMIT)  
Karachi, Pakistan

Building AI automation solutions with n8n

---

## 🔗 Useful Links

- **n8n Docs:** https://docs.n8n.io/
- **OpenAI Docs:** https://platform.openai.com/docs/
- **Google Sheets API:** https://developers.google.com/sheets/api/
- **LangChain:** https://js.langchain.com/

---

**Ready to chat with your data?** 🚀

Simply import this workflow, add your credentials, and start asking questions about your Google Sheets!
