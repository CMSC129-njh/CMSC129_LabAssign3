# 🤖 CMSC 129 Laboratory Assign 3 Guide: AI Integration (Chatbot/Assistant)

**Author:** Nikko Gabriel Hismaña

---

### NOTE 1: I WILL DEDUCT POINTS IF I FIND OUT THAT YOU RAN OUT OF FREE CREDITS AND HAD TO SPEND MONEY oN THIS LAB. You can always use multiple AI APIs or use Ollama to run a local model for free.

### NOTE 2: Also, I know you're not going to _read the entire lab guide_ (as usual), but at least read the **"Overview" and "Application Requirements"** sections carefully.

![NOT_ASKING](images/not_asking.jpg)

## 📋 Overview

Enhance your existing web application (Lab 1 or Lab 2) by integrating AI capabilities through chatbot and assistant features. This lab will help you understand how to integrate Large Language Models (LLMs) into web applications for natural language interaction and automated operations.

**Choose ONE of your previous labs:**

- **Lab 1**: Full-Stack CRUD Application (MEAN/MERN/FEAN/FERN)
- **Lab 2**: Laravel MVC CRUD Application

**What you'll add:**

- AI Chatbot for handling user inquiries about your data (Minimum Req)
- Smarter AI Assistant capable of better responses, and performing CRUD operations through natural language (Expanded Req)

**Tech Stack Options:**

- OpenAI GPT API (GPT-3.5/GPT-4)
- Google Gemini API
- Anthropic Claude API
- Groq API (fast inference) --- not to be confused with Grok (from Twitter, yes, it's still Twitter not X)
- Local LLMs (Ollama) --- free, but requires a good laptop with a decent GPU for better performance

**INSTRUCTOR'S NOTE:**

- You are free to use ANY AI API or local model. Free tiers are available for most cloud APIs.
- The easiest and most convenient option is arguably Google Gemini (especially since you have to test multiple times during development).
- If you have a good laptop with a decent GPU, you can also try running a local LLM with Ollama or LM Studio to avoid API costs and rate limits.
- Performance (response time) is not a grading criterion, but what's important is successful integration AND accurate responses.

---

## 📑 Table of Contents

- [📋 Overview](#-overview)
- [🎯 Learning Objectives](#-learning-objectives)
- [✅ Application Requirements](#-application-requirements)
  - [🤏 Minimum Requirements](#-minimum-requirements)
  - [➕ Expanded Requirements](#-expanded-requirements)
- [🛠️ Tech Stack Prerequisites](#️-tech-stack-prerequisites)
- [📁 Project Structure](#-project-structure)
- [💻 Implementation Guide](#-implementation-guide)
- [📤 Submission Requirements](#-submission-requirements)
- [📊 Rubrics for Grading](#-rubrics-for-grading)
- [📚 Helpful Resources](#-helpful-resources)
- [💡 Common Issues & Solutions](#-common-issues--solutions)
- [ Getting Started Checklist](#-getting-started-checklist)
- [🎯 Tips for Success](#-tips-for-success)
- [🌟 Bonus Ideas](#-bonus-ideas-optional)

---

## 🎯 Learning Objectives

- Integrate third-party AI APIs into web applications
- Implement conversational interfaces with LLMs (AKA Chatbots)
- Design and implement function calling / tool use patterns
- Handle natural language processing for CRUD operations (Expanded)
- Practice prompt engineering for specific use cases (Very important to attain good results)
- Implement security best practices for API key management (environment variables, backend proxy)
- Understand the difference between inquiry chatbots and action-capable assistants (if you did the expanded)

---

## ✅ Application Requirements

Before you start, create a GitHub repository for your project named **"CMSC129-Lab3-LastNameFNInitials"** (e.g., CMSC129-Lab3-HismanaNG).
Note: To ensure that it's from your Lab 1 or 2, fork your Lab 1 or Lab 2 repository and rename it, but make sure to update the README.md with the new lab requirements.

### 🤏 Minimum Requirements

To get the passing score in the Features rubrics, your application must implement the following:

#### 1. AI Chatbot for Inquiries

**Purpose:** Answer questions about your existing data using natural language.

**Requirements:**

- Accept natural language queries from users
- Retrieve and process relevant data from your database
- Provide conversational responses with accurate information
- Handle _at least 5 different types of inquiries_ related to your data (See Example Queries below)
- Maintain conversation context (at least last 3-5 messages; i.e. you can ask follow-up questions that reference previous responses)
- Provide graceful error handling for unclear queries

**Example Queries (for a Menu System from Lab 2):**

- "What menu items do you have?"
- "Show me all desserts under 50 pesos"
- "What's the most expensive item?"
- "How many categories are there?"
- "Tell me about the vegetarian options"

**Example Queries (for a Todo App from Lab 1):**

- "What tasks are due today?"
- "Show me all high-priority tasks"
- "How many completed tasks do I have?"
- "What's my oldest pending task?"
- "List tasks in the 'Work' category"

#### 2. Dummy Data

**Requirements:**

- Populate your database with at least **10-20 sample records**
- Data should be realistic and diverse enough to test different query types
- Include various categories, statuses, or types (depending on your application)
- It's _recommended_ to use database seeders (Laravel) or seed scripts (Node.js) to automate data insertion

#### 3. On-Page Chat Interface

**Requirements:**

- **Integrated widget on main page** - The chatbot must be embedded as a floating widget, modal, or sidebar on your homepage/main page **(NOT a separate page)**
- Users should be able to interact with the chatbot **while viewing their main content** (e.g., to-do list, menu items)
- Message history display (i.e. show previous messages in the chat window)
- User input field with send button
- Loading indicators while AI processes (not really needed but could affect Design Rubrics)
- Error messages for failed requests
- Toggle button to open/close chat widget
- Clean and intuitive UI that doesn't obstruct main page functionality (For Design Rubrics mostly)

**Example Implementation:**

- Floating chat button in bottom-right corner
- Chat window appears above the button when clicked
- Users can ask questions while still seeing their data on the main page

### Non-Functional Requirements

1. **API Security:** (Best Coding Practices Rubrics)

- **API keys must NOT be exposed** in frontend code or GitHub
- Use environment variables (`.env` file)
- Implement backend proxy for API calls
- **NO direct API calls from frontend to AI services**
- You should have an `.env.example` file in your GitHub with instructions on how to set up the actual `.env` file with API keys (but without the actual keys)

2. **Documentation**: (Features Rubrics)
   - Update your README.md with:
     - AI features description
     - Which AI service/model you used
     - Setup instructions (how to get API keys)
     - Environment variables needed
     - Example queries users can try
     - Screenshots of chatbot interactions (both inquiry and CRUD if you did the expanded features)

3. **User Experience**: (Design Rubrics)
   - Responsive chat interface
   - Clear separation between chatbot and assistant features
   - Typing indicators or loading states
   - Error messages that don't expose sensitive information

4. **Code Quality**: (Best Coding Practices Rubrics)
   - Proper error handling for API failures
   - Rate limiting awareness
   - Efficient database queries
   - Clean separation of concerns (chatbot logic separate from CRUD logic)
   - Clean project structure for maintainability

5. **Database Access**: (Features Rubrics)
   - The AI should interact with your database through your backend API routes, **not directly** (Can you just imagine if your AI has full direct access to your database? Like... Hello. 😪).
   - This means you need to create API endpoints that the AI can call to retrieve or modify data based on user queries. (This can be a bit tricky to implement, so don't hesitate to use GitHub Copilot/ChatGPT/Claude to help you out).

---

### ➕ Expanded Requirements

To get a perfect score in the Features Rubrics, **implement the minimum PLUS the following enhanced features**:

#### 1. AI Assistant for CRUD Operations

**Purpose:** Allow users to perform CRUD (Create, Read, Update, Delete) operations using natural language commands. This is ON TOP OF the inquiry chatbot. So the assistant should be able to do everything the chatbot can do (and be smarter with context handling) PLUS do CRUD operations. Destructive operations need to have confirmation (it's up to you how to implement this as long as you follow good UX practices).

**Requirements:**

- Parse natural language commands into CRUD operations
- Implement function calling / tool use pattern
- Support all CRUD operations:
  - **Create**: Add new records via chat
  - **Read**: Query and display records (covered by basic chatbot)
  - **Update**: Modify existing records via chat
  - **Delete**: Remove records via chat (with confirmation)
- **ALWAYS** Confirm action before executing destructive operations (Update/Delete)
- Provide success/failure feedback
- Show updated data after operations (both in the chat and on the main page --- "Here are the things we deleted/updated/created: ..." in chatbot, and then it should actually reflect on the main page as well)

**Example Commands (Menu System):**

- "Add a new dessert called 'Halo-halo' priced at 50 pesos in the Desserts category" (Create)
- "Update the price of 'Lechon Kawali' to 180 pesos" (Update)
- "Delete all menu items that have Meat since it's Holy Week" (Delete)
- "Increase all prices by 20%" (very sad Update)

**Example Commands (Todo App):**

- "Create a new task: 'Finish Lab 3' with high priority due tomorrow"
- "Mark task #5 as completed"
- "Delete all completed tasks from last month"
- "Change the due date of 'Submit report' to next Friday"

#### 2. Intelligent Context Awareness (AKA "better Chatbot")

**Requirements:**

- Maintain conversation context across multiple messages
- Handle follow-up questions that reference previous responses
- Support pronouns and implicit references (e.g., "What about its price?" after asking about an item; the AI should understand "its" refers to the previously mentioned item --- this is a common issue with basic implementations, so make sure to test this. And it's a good way to learn and practice prompt engineering to achieve better context handling.)
- Remember user preferences within a session
- Implement conversation history (at least last 10 messages)
- _**TLDR**_: I will deduct scores if your AI assistant has the average Filipino Reading Comprehension or has Alzheimer's.

**Example Conversation:**

```
User: "Show me all menu items"
AI: "Here are all menu items: [list]"
User: "Which ones are under 100 pesos?"
AI: [Filters previous results]
User: "Now remove non-vegetarian options"
AI: [Filters again and updates the filtered items]

or for To-Do List
User: "What tasks do I have?"
AI: "You have 5 tasks: [list]"
User: "Which ones are high priority?"
AI: [Filters previous results]
User: "Which ones are due this week?"
AI: [Filters again and updates the filtered tasks --- the high priority tasks that are due this week]

```

NOTE: As usual you need to implement BOTH for the perfect score. But you can still get partial expended feature points if you only implement only one of the two expanded reqs.

---

## 🛠️ Tech Stack Prerequisites

### Common Prerequisites

- Completed **Lab 1** OR **Lab 2** (working application with CRUD operations)
- Node.js (v16.x or higher) - for both MERN and Laravel (npm packages)
- Code Editor (VS Code with all the extensions to make it easier to do the development AND demo)
- Web Browser

### AI Service Options (Choose ONE... or more\*)

\*You can actually use multiple AI APIs just in case you run out of free credits on one of them. In fact, you can have a fallback mechanism where if one API fails (e.g., due to rate limits), it automatically tries another API. This is not required, but it's a good way to avoid running out of free credits and also shows advanced implementation skills. (Basically, it's the same as applying the Backup Database concept back in Lab 1, but now for AI APIs instead of databases.)

#### Option 1: OpenAI API (GPT-3.5/GPT-4)

- [Create OpenAI Account](https://platform.openai.com/)
- [API Keys](https://platform.openai.com/api-keys)
- **Free tier:** $5 free credit for new accounts
- **Pricing:** Pay-as-you-go after free credit (but don't)
- **Recommended for:** Best natural language understanding, function calling support
- **Library:** `openai` (npm)

#### Option 2: Google Gemini API

- [Google AI Studio](https://makersuite.google.com/app/apikey)
- **Free tier:** 60 requests per minute
- **Pricing:** Free tier available
- **Recommended for:** Free tier with good capabilities
- **Library:** `@google/generative-ai` (npm)

#### Option 3: Anthropic Claude API

- [Create Anthropic Account](https://console.anthropic.com/)
- **Free tier:** $5 free credit for new accounts
- **Pricing:** Pay-as-you-go
- **Recommended for:** Strong reasoning, function calling
- **Library:** `@anthropic-ai/sdk` (npm)

#### Option 4: Groq API

- [Groq Console](https://console.groq.com/)
- **Free tier:** Generous free tier with fast inference
- **Pricing:** Free tier available
- **Recommended for:** Fast responses, free tier
- **Library:** `groq-sdk` (npm)

#### Option 5: Local LLMs (Ollama/LM Studio)

- [Ollama](https://ollama.ai/) - Run LLMs locally
- [LM Studio](https://lmstudio.ai/) - GUI for local LLMs
- **Free tier:** Completely free (runs on your machine)
- **Pricing:** Free (requires GPU for better performance)
- **Recommended for:** Privacy, no API costs, offline capability
- **Library:** API compatible with OpenAI format

**NOTE:** For this lab, I recommend starting with **Gemini** (free tier) or **Groq** (fast + free) for ease of use. Or Ollama (Qwen2.5b) if you have a good laptop.

### Required Dependencies

For Node.js/Express (Lab 1 or Lab 2 adaptation):

```bash
npm install openai @google/generative-ai dotenv
# OR for other providers
npm install groq-sdk @anthropic-ai/sdk
```

For Laravel (Lab 2):

```bash
composer require openai-php/client
# OR use HTTP client with any API
```

### Useful VS Code Extensions

- Thunder Client / Postman - API testing
- REST Client - Test API endpoints
- ENV - Environment variable management
- Better Comments - Code documentation

---

## 📁 Project Structure

Again, this is just a suggested structure. You can organize your code differently as long as it's clean and maintainable. The key is to separate concerns (chatbot logic, CRUD logic, AI service integration) and keep your API keys secure.

### For Lab 1 Projects (MEAN/MERN/FEAN/FERN):

```
your-lab1-project/
├── client/                     # Frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── ChatBot.jsx/.vue/.ts     # Chatbot component
│   │   │   ├── ChatMessage.jsx          # Message component
│   │   │   └── ChatInput.jsx            # Input component
│   │   └── services/
│   │       └── chatService.js           # API calls to backend
│   └── ...
├── server/                     # Backend
│   ├── routes/
│   │   ├── chat.js             # Chat endpoints
│   │   └── assistant.js        # Assistant endpoints (CRUD via AI)
│   ├── services/
│   │   ├── aiService.js        # AI API integration
│   │   ├── promptService.js    # Prompt engineering
│   │   └── functionService.js  # Function calling handlers
│   ├── models/                 # Your existing models
│   ├── .env                    # API keys (NOT in Git!)
│   └── server.js
├── README.md                   # Updated documentation
└── .gitignore                  # Include .env!
```

### For Lab 2 Projects (Laravel):

```
your-lab2-project/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── ChatBotController.php       # Chatbot logic
│   │   │   ├── AIAssistantController.php   # AI CRUD operations
│   │   │   └── YourExistingController.php
│   ├── Services/
│   │   ├── AIService.php                   # AI API integration
│   │   ├── PromptService.php               # Prompt engineering
│   │   └── FunctionCallService.php         # Function calling
├── resources/
│   ├── views/
│   │   ├── layouts/
│   │   ├── chat/
│   │   │   ├── index.blade.php             # Chat interface
│   │   │   └── components/
│   │   │       └── chat-widget.blade.php   # Chat widget
│   ├── js/
│   │   └── chatbot.js                      # Frontend chat logic
├── routes/
│   ├── web.php                             # Add chat routes
│   └── api.php                             # Optional API routes
├── database/
│   └── seeders/
│       └── DummyDataSeeder.php             # Seed dummy data
├── .env                                    # Add AI API keys
└── README.md                               # Updated docs
```

**NOTE:** The chatbot widget should be accessible from the main page where users view their data (e.g., dashboard, to-do list page, menu management page), allowing them to ask questions and perform actions without navigating away.

---

## 💻 Implementation Guide

You have creative freedom in implementing the AI integration. Use the resources below and your knowledge from previous labs to build your solution. The key requirements are outlined above.

### Quick Start Overview

1. **Choose your base project** (Lab 1 or Lab 2)
2. **Select an AI service** (OpenAI, Gemini, Groq, etc.)
3. **Get API keys** from your chosen provider (or setup local LLM)
4. **Install required dependencies** for AI integration
5. **Create dummy data** in your database (10-20 records)
6. **Build the AI service layer** to communicate with the API
7. **Implement the chat UI widget** on your main page
8. **Test thoroughly** before your demo

NOTE: Sounding like a broken record here, but make sure that you do not let your AI directly access your database. The AI should only interact with your backend API routes, and then your backend API routes will interact with the database. This is a crucial security practice to prevent unauthorized access and potential data breaches.

#### Getting API Keys

- **OpenAI**: Visit [OpenAI Platform](https://platform.openai.com/) → API Keys
- **Google Gemini**: Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
- **Groq**: Visit [Groq Console](https://console.groq.com/)
- **Anthropic Claude**: Visit [Anthropic Console](https://console.anthropic.com/)

**IMPORTANT:** Never commit API keys to GitHub! Use `.env` files and add them to `.gitignore`.

### Implementation Tips

- Start with the basic inquiry chatbot before adding CRUD functionality
- Test your API connection separately before integrating with your app
- Use the AI service free tiers wisely to avoid costs
- Focus on prompt engineering for better responses
- Implement proper error handling for API failures
- Make the chat widget non-intrusive to the main UI

### 👨‍🏫 My Personal Tips

- If you're using Lab1 (which uses MongoDB or Firebase), one common issue is that the AI might not understand the data structure. Make sure to format your prompts in a way that clearly explains the schema of your data. For example, if you have a menu item with fields like `name`, `price`, and `category`, you can include this information in your prompt to help the AI understand how to query it.
- For Lab2 (Laravel), you can leverage Eloquent's capabilities to make your AI assistant more powerful. For example, you can create specific functions that the AI can call to perform complex queries or updates, and then use function calling in OpenAI to trigger those functions based on user input.
- Now, the big question for those using Lab1 for this exercise is _"How do I make my AI read my cloud-based database? (i.e. MongoDB Cloud/Firebase)"_ The answer is that **you don't**. You create an API route in your Express backend that the AI can call to retrieve data from your database. Then, in your AI prompts, you can instruct the AI to call that API route with specific parameters based on the user's query. This way, the AI doesn't need direct access to your database; it just interacts with your backend API, which then interacts with the database. _(TL;DR: The AI calls your backend API, and your backend API calls the database. The AI **should never directly interact** with the database, which is more secure and manageable.)_

---

## 📤 Submission Requirements

### Deliverables

1. **F2F Demo and Defense**

   Be prepared to answer questions on:
   - How you integrated the AI API
   - The difference between inquiry chatbot and CRUD assistant
   - How function calling / tool use works
   - Prompt engineering strategies you used
   - How you handle conversation context
   - Security measures for API keys
   - Error handling and edge cases
   - How your AI service communicates with the database

2. **GitHub Repository**
   - Complete source code
   - Updated README.md with AI integration documentation
   - `.env.example` file (WITHOUT actual API keys)
   - Clear setup instructions
   - Demo screenshots/videos

**Refer to our Google Sheet for the deadlines and demo schedule.**

---

## 📊 Rubrics for Grading

### Grading Rubrics

![RUBRICS](images/rubrics.png)

**NOTE:** As usual, **30% deduction if late.** And I added a new criterion for "Best Coding Practices".

---

## 📚 Helpful Resources

### Official Documentation

- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Google Gemini API Docs](https://ai.google.dev/docs)
- [Anthropic Claude API Docs](https://docs.anthropic.com/)
- [Groq API Documentation](https://console.groq.com/docs)
- [Ollama Documentation](https://ollama.ai/docs)

### Tutorials & Guides

- [OpenAI Function Calling Guide](https://platform.openai.com/docs/guides/function-calling)
- [Prompt Engineering Guide](https://www.promptingguide.ai/)
- [Building AI Chatbots Tutorial](https://www.youtube.com/results?search_query=build+ai+chatbot+nodejs)
- [Gemini API Quickstart](https://ai.google.dev/tutorials/web_quickstart)

### Tools & Libraries

- [Thunder Client](https://www.thunderclient.com/) - VS Code API testing
- [Postman](https://www.postman.com/) - API development platform
- [LM Studio](https://lmstudio.ai/) - Local LLM studio
- [Ollama](https://ollama.ai/) - Run LLMs locally

### Learning Platforms

- [DeepLearning.AI](https://www.deeplearning.ai/) - AI/ML courses
- [OpenAI Cookbook](https://cookbook.openai.com/) - Code examples
- [Hugging Face](https://huggingface.co/) - AI models and resources (Credit: Hernia)

---

## 💡 Common Issues & Solutions

### Issue 1: API Key Not Working

**Solution:**

```bash
# Check .env file is loaded
console.log(process.env.OPENAI_API_KEY); // Should not be undefined

# Restart server after .env changes
```

### Issue 2: Rate Limiting Errors

**Solution:**

- Implement request throttling on frontend
- Add delays between requests
- Use free tier limits wisely
- Use multiple AI APIs as fallback (kinda like your Backup Database strategy from Lab 1)
- Consider local LLMs for development

### Issue 3: Context Too Large

(might not be as common of an issue, but can happen if you send too much data or conversation history to the AI especially when you're testing a LOT)

**Solution:**

- Limit data sent to AI (filter/paginate)
- Summarize large datasets
- Only send relevant fields

### Issue 4: Slow Response Times

**Solution:**

- Use faster models (GPT-3.5 instead of GPT-4)
- Consider Groq for fast inference
- Implement loading indicators
- Use local LLMs (Ollama)
- Upgrade your laptop. (Just kidding... but seriously, if you're running local LLMs, a good GPU can make a huge difference in performance.)

### Issue 5: Function Calling Not Working

**Solution:**

- Check function schema matches OpenAI format
- Ensure model supports function calling (GPT-3.5-turbo or newer)
- Validate function parameters
- Test with Gemini or Claude if OpenAI fails

---

## 🚀 Getting Started Checklist

### Setup Phase

- [ ] Choose base project (Lab 1 or Lab 2)
- [ ] Choose AI service (OpenAI/Gemini/Groq/etc.)
- [ ] Create account and get API keys
- [ ] Install required dependencies
- [ ] Configure environment variables (.env file)
- [ ] Create .env.example file (without actual keys)
- [ ] Seed dummy data into database (10-20 records)

### Backend Implementation

- [ ] Implement AI service layer (handles API communication)
- [ ] Create backend API routes for data access
- [ ] **Ensure AI accesses database ONLY through backend API routes**
- [ ] Create chat API routes (for inquiry chatbot)
- [ ] Implement proper error handling and validation
- [ ] Test API endpoints independently

### Frontend Implementation

- [ ] Build chat UI widget (floating/modal on main page, NOT separate page)
- [ ] Implement message history display
- [ ] Add loading indicators and error messages
- [ ] Test chat widget integration on main page
- [ ] Ensure users can view main content while chatting

### Testing & Documentation

- [ ] Test inquiry chatbot with various queries
- [ ] Verify conversation context is maintained (3-5 messages minimum)
- [ ] **(Expanded)** Implement function calling for CRUD operations
- [ ] **(Expanded)** Test CRUD operations via natural language
- [ ] **(Expanded)** Test context awareness with follow-up questions
- [ ] Update README.md with AI features documentation
- [ ] Add screenshots of chatbot interactions
- [ ] Test thoroughly across different scenarios
- [ ] Prepare for demo and defense

---

## 🎯 Tips for Success

1. **Start Simple**: Get basic inquiry chatbot working first, then add CRUD functionality
2. **Test Frequently**: Test each feature as you build it
3. **Use Free Tiers**: Start with Gemini or Groq to avoid costs
4. **Prompt Engineering**: Spend time crafting good system prompts (this is literally the heart and soul of your AI integration, so don't rush this part)
5. **Error Handling**: Always handle API failures gracefully
6. **Security First**: Never expose API keys in frontend or Git
7. **Context Management**: Keep conversation history manageable
8. **Documentation**: Document your code as you write it

---

## 🌟 Bonus Ideas (Optional)

Try these:
(I mean... they won't be graded, but hey, it's worth the experience --- not to mention you can show it off in your portfolio for your internship applications.)

- **Voice Input**: Add speech-to-text for voice commands
- **Multi-language Support**: Handle Filipino/English queries (easy with some models)
- **Chat History Persistence**: Save conversations to database
- **Export Conversations**: Let users download chat logs
- **Empathic Chatbot**: Detect user frustration and respond accordingly
- **Suggested Queries**: Show example questions users can ask
- **Typing Animation**: Add realistic typing effect for AI responses (just don't use the typewriter sound effects from Keith's project last sem)
- **Dark Mode**: Toggle between light/dark chat themes
- **Mobile Responsive**: Ensure chat works great on mobile

---

**Good luck with your lab and make sure not to cram! 🤖✨**
