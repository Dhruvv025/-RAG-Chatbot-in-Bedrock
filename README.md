# 🤖 RAG Chatbot with Amazon Bedrock and Llama 3

This project demonstrates how to build a powerful, serverless, and context-aware AI chatbot using the Retrieval-Augmented Generation (RAG) technique on Amazon Web Services (AWS). The chatbot leverages Amazon Bedrock to connect a Large Language Model (Meta's Llama 3) with a private knowledge base stored in Amazon S3, enabling it to answer questions based on your custom documents.

---

## 📖 Project Overview

Standard AI chatbots like ChatGPT have broad, general knowledge but cannot answer questions about your private documents or specific internal data. This project solves that problem by implementing a RAG pipeline.

The final application is a chatbot that becomes an expert on any set of documents you provide. It can be used to create customer support bots, internal documentation search tools, or personal research assistants. This project walks through the entire process, from setting up the data storage to deploying and testing the intelligent chatbot.

---

## ✨ Key Features

-   **Serverless Architecture**: Built entirely on managed AWS services, requiring no server management.
-   **Custom Knowledge Base**: The chatbot's knowledge is sourced from personal documents uploaded to a private S3 bucket.
-   **Retrieval-Augmented Generation (RAG)**: Enhances the LLM's responses by retrieving relevant information from the custom knowledge base before generating an answer.
-   **Vector Search**: Uses Amazon OpenSearch Serverless to perform efficient, semantic searches on the document embeddings.
-   **State-of-the-Art LLM**: Utilizes Meta's Llama 3 Instruct model for high-quality, conversational responses.

---

## 🖼️ Project Architecture:

Here you can add diagrams illustrating the project's functionality and architecture.

**High-Level User Interaction Flow:**


<img width="751" height="357" alt="Screenshot 2025-08-01 225348" src="https://github.com/user-attachments/assets/3e7f5cae-1f05-4649-a711-bb9e4e2c520a" />


**Detailed System Architecture:**


<img width="690" height="365" alt="Screenshot 2025-08-01 225306" src="https://github.com/user-attachments/assets/5880c0ba-ddb5-4115-99af-d9619ca611d4" />

---

## 🏗️ Architecture

The project follows a standard RAG pipeline on AWS. The workflow for a user query is as follows:

1.  **User Query**: The user sends a question to the chatbot interface in Amazon Bedrock.
2.  **Query Embedding**: The query is converted into a numerical vector representation using the Titan Text Embeddings V2 model.
3.  **Vector Search**: The system searches the Amazon OpenSearch Vector Store to find the most relevant "chunks" of text from the source documents.
4.  **Context Augmentation**: The retrieved text chunks are added to the user's original prompt as context.
5.  **Response Generation**: The augmented prompt (context + original query) is sent to the Llama 3 70B Instruct model.
6.  **Final Answer**: The LLM generates a human-like, context-aware response, which is displayed to the user.


User Query --> [Bedrock] --> Embed Query (Titan) --> Search (OpenSearch) --> Retrieve Relevant Docs --> Augment Prompt --> Generate Response (Llama 3) --> Final Answer


---

## 🧰 Tech Stack & AWS Services Used

-   **Amazon Bedrock** – The central service for building and scaling generative AI applications.
-   **Amazon S3** – Secure, scalable data source for the custom documents.
-   **Amazon OpenSearch Serverless** – Vector store for indexing and searching document embeddings.
-   **AWS IAM** – Manages access control and service roles.
-   **Titan Text Embeddings V2** – Foundation Model for converting text into numerical embeddings.
-   **Llama 3 70B Instruct** – Foundation Model for generating conversational responses.

---

## 🚀 Setup and Usage

To replicate this project, you will need an AWS account. The following steps summarize the setup process:

1.  **Store Documents in S3**
    -   Create a new Amazon S3 bucket in your desired region (e.g., `us-east-2`).
    -   Upload your custom documents (`.pdf`, `.txt`, `.docx`, etc.) to the bucket.

2.  **Create a Knowledge Base in Bedrock**
    -   Navigate to the Amazon Bedrock console and select "Knowledge Base".
    -   Click "Create Knowledge Base".
    -   Provide a name and create a new IAM service role to grant Bedrock the necessary permissions.
    -   Select your S3 bucket as the Data Source.

3.  **Configure Embeddings and Vector Store**
    -   For the embeddings model, select **Titan Text Embeddings V2**.
    -   For the vector store, choose **"Quick create a new vector store"**. This will automatically provision an **Amazon OpenSearch Serverless** instance.

4.  **Enable Model Access**
    -   In the Bedrock console, navigate to **Model access**.
    -   Request access for the following models: `Titan Text Embeddings V2` and `Llama 3 70B Instruct`.

5.  **Sync Data Source**
    -   Once the Knowledge Base is created, navigate to its "Data source" section.
    -   Select your S3 data source and click **Sync**. This process ingests the documents, chunks them, creates embeddings, and stores them in OpenSearch.

6.  **Test the Chatbot**
    -   After the sync is complete, use the **"Test Knowledge Base"** window in the Bedrock console.
    -   Select the **Llama 3 70B Instruct** model and start asking questions related to your documents.

---
## 🖼️ Project Screenshot:


<img width="1919" height="1009" alt="Screenshot 2025-08-01 192446" src="https://github.com/user-attachments/assets/2e6e67bf-9118-409a-bf90-95e3618480aa" />


<img width="1919" height="1014" alt="Screenshot 2025-08-01 192518" src="https://github.com/user-attachments/assets/d8039b70-c5f0-482b-9f1b-53a62c9750f5" />


<img width="1919" height="1007" alt="Screenshot 2025-08-01 192639" src="https://github.com/user-attachments/assets/1ee47829-b9bb-4bdc-a8a9-1ffe15e82aa7" />


<img width="1919" height="1009" alt="Screenshot 2025-08-01 192859" src="https://github.com/user-attachments/assets/44437f1f-6577-4492-a46f-9dae36fd6e6e" />


<img width="1914" height="1006" alt="Screenshot 2025-08-01 192922" src="https://github.com/user-attachments/assets/18714a9f-4a3e-47bf-b574-807954aa42bf" />

 
<img width="1919" height="1009" alt="Screenshot 2025-08-01 193007" src="https://github.com/user-attachments/assets/771e7bba-9da5-49a7-a1e3-3c8c32b60824" />


<img width="1919" height="1008" alt="Screenshot 2025-08-01 193308" src="https://github.com/user-attachments/assets/e41e9cbf-4a36-42db-a292-125dfb567989" />


## 🧠 Key Concepts Learned

-   **Retrieval-Augmented Generation (RAG)**: Understood the full workflow of a RAG system, from data ingestion to response generation.
-   **Embeddings**: Learned that embeddings are numerical representations of text that capture semantic meaning, enabling effective similarity searches.
-   **Vector Stores**: Gained experience with vector databases (OpenSearch) and their role in storing and efficiently querying high-dimensional vectors.
-   **On-Demand vs. Provisioned Inference**: Encountered and troubleshooted real-world issues related to model inference types.
-   **AWS Service Integration**: Successfully integrated multiple AWS services (S3, Bedrock, OpenSearch) to build a complete AI application.

---
