# SaynShareApp
AI-assisted customer feedback platform enabling multimedia review capture and exportable data to drive smarter decisions, built with Bolt, Supabase, and Netlify.

**Technical Overview**

This is an AI-assisted customer feedback platform that enables business owners to collect rich, multi-format customer insights through a shareable feedback link and QR code.
The application was rapidly developed using Bolt for AI-accelerated frontend development, Supabase as the backend platform, and Netlify for deployment and hosting. The system follows a serverless, event-driven architecture with AI-powered conversational intelligence.

-----------------------------------------------------------------------------------------------------------------------

**System Architecture**

**Frontend Layer**
The client application is built using Bolt-generated code with a focus on modular, component-driven UI.

Key responsibilities:
Business registration and authentication flows
Dynamic feedback form rendering
Real-time AI chat interface
Media capture (camera/microphone access)
QR code generation and unique feedback link sharing
Support contact modal

**Browser APIs used:**

**1. Web Speech API (Text-to-Speech)**
Converts Gemini responses into audible speech
Improves accessibility and engagement
Handles voice playback lifecycle on the client

**2. MediaDevices API**
Live image/video capture from user device
Stream handling before upload
Permission-based secure access

**3. Fetch API**
Secure communication with Supabase Edge Functions
Handles authenticated requests

-------------------------------------------------------------------------------------------------------------------------

**AI Conversation Pipeline**
**Gemini 2.0 Flash** powers conversational feedback

Edge Functions orchestrate multi-turn AI chat:
1. Customer sends message → frontend
2. Edge Function calls Gemini with dynamic prompts
3. AI generates context-aware follow-up questions
4. Web Speech API converts AI text → audio
5. Conversation is stored in Supabase

Conversation intelligence includes:
1. Automatic summary generation
2. Sentiment analysis
3. Key insights extraction for business

Conversation state is maintained to enable multi-turn dialogue continuity.

----------------------------------------------------------------------------------------------------------------------------

**Backend Layer (Supabase)**

Supabase provides the full backend stack:
1. Managed PostgreSQL database for structured and flexible data:
businesses, feedback_sessions, customer_feedback, conversational_turns, email_verifications, trigger_execution_log

2. Authentication for business registration and secure login

3. Row Level Security (RLS) to isolate business-specific data

4. Triggers for automated post-processing

5. Supabase Storage for media uploads (video/image) with secure URLs

6. Edge Functions for serverless logic:
    Gemini Chat Handler – manages AI conversations
    Conversation Summary – summarizes AI chats with sentiment analysis
    Send Verification Email & Veriy Email Code– sends OTPs via Google API to verify customers
    Support Email Sender – routes messages from contact modal to platform Gmail

-------------------------------------------------------------------------------------------------------------------------------


**Email and Verification Integration**
**Google API** integration for secure email sending

Supports:
Customer email verification before submitting feedback
Contact support messages from business owners

Secrets managed securely via Supabase environment configuration

--------------------------------------------------------------------------------------------------------------------------------

**Media Handling Pipeline**
Live capture of video, audio, images from the browser

Stream handling before upload:
  Compresses files for faster uploads
  Converts formats if necessary
  Attaches metadata (timestamps, customer ID)
  
Uploads are stored in Supabase Storage with secure access links

--------------------------------------------------------------------------------------------------------------------------------

**Security and Scalability**

Authentication & authorization via Supabase Auth
Tenant isolation using RLS
Secure secrets and API keys stored in Supabase and Netlify
Stateless, serverless Edge Functions for scalable, event-driven workflows
Efficient multi-format media handling and AI orchestration

--------------------------------------------------------------------------------------------------------------------------------

**Deployment & DevOps**

**Hosting**
Netlify for frontend hosting
Global CDN distribution
Automatic builds from repository

**Serverless Runtime**
Supabase Edge Functions (Deno runtime)
Stateless compute model
Horizontal scalability

**Environment Management**
Separate configs for dev/prod
Secure secret injection
Build-time variable injection

--------------------------------------------------------------------------------------------------------------------------------

**AI-Assisted Development**

Bolt for primary AI-assisted frontend development
Claude.ai for complex debugging, code refinement, and prompt engineering
Hybrid workflow enabled rapid prototyping while maintaining production-quality architecture

---------------------------------------------------------------------------------------------------------------------------------

**Experience effortless feedback collection—open the app here:** (https://saynshare.netlify.app/)

---------------------------------------------------------------------------------------------------------------------------------
