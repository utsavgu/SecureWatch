# Secure Watch - AI-Powered Security Surveillance

**Built for Hack@Brown 2026**  
**Team:** Utsav, Petra, Ana, Iulian

## Inspiration
In an era where security cameras are everywhere but meaningful surveillance is scarce, we saw an opportunity to transform passive recording systems into intelligent security guardians. Our inspiration came from real-world incidents where crucial moments were missed despite having camera coverage, and the overwhelming challenge security personnel face in monitoring multiple video feeds simultaneously. We wanted to create a solution that doesn't just record but understands, analyzes, and acts, whether it's for local businesses like grocery markets to bigger organizations like hospitals and shopping malls.

## What it does
Secure Watch is an intelligent video surveillance platform that detects crime, suspicious activities and life threatening events such as fainting and choking and sends phone alerts to alert security of the issue. Our intelligent model generates time-stamped incident reports with video evidence. It has 3 main features:
1. Real-time analysis of video streams using Google's Gemini Visual Language Model
2. An upload feature that uploads an existing mp4 file for crime analysis
3. A library of saved livestream footage and mp4 uploads, with detailed security analysis complete with timeline and information which is saved with each entry

### Additional features
* Sends instant alerts to security through email/phone notifications
* Provides an intuitive dashboard for monitoring multiple cameras
* Offers an OpenAI powered assistant that provides contextual support. The bot is fed real-time information about the ongoing event and can respond to user queries, such as "What should I do in this situation" if someone has passed out, helping with quick context-aware advice
* Offers both real-time streaming and uploaded video analysis
* Statistics page which offers an AI summary, chart analysis, and the option to export to CSV.

## How we built it
Our tech stack combines modern tools for a robust, scalable solution:
* **Frontend**: The UI is built with Next.js 13+ and TypeScript, paired with Tailwind CSS for a sleek, responsive design. This ensures a seamless experience for users across different devices.
* **Backend**: We use Supabase for secure user authentication and database management, allowing for easy access control and efficient data handling.
* **AI Processing**: Secure Watch uses Google's Gemini Visual Language Model (VLM) for real-time video analysis and TensorFlow.js for processing video streams on the client side. These models enable accurate event detection, ranging from criminal activity to health-related emergencies.
* **Email/Phone Service**: Resend API powers our email and phone notification system, ensuring that alerts are sent in real-time with minimal delays.
* **Real-time Updates**: We leverage the Canvas API for live updates, ensuring that Secure Watch's real-time analysis is fast and accurate, even as it processes multiple video streams.
* **Contextual Assistance**: OpenAI’s language models are integrated to power our assistant bot, which helps security teams with situational guidance. The bot uses context from the most recent events to offer real-time advice, improving the decision-making process during critical moments.

## Challenges we ran into
1. **Performance Optimization**: Balancing real-time video processing with browser performance and Gemini rate limits
2. **AI Model Accuracy**: Fine-tuning detection algorithms to minimize false positives
3. **Video Stream Handling**: Managing multiple video streams without overwhelming the system

## Accomplishments that we're proud of
* Created a fully functional AI surveillance system at Hack@Brown 2025
* Achieved real-time processing with minimal latency
* Implemented a beautiful, intuitive user interface
* Built a scalable architecture that can handle multiple cameras
* Developed a system that's accessible through any modern browser

## What we learned
* Advanced video processing techniques in the browser
* Real-time data handling with WebSocket connections to handle real-time updates effectively
* AI model optimization for edge cases
* Complex state management in React applications, especially when dealing with large datasets
* Integration of multiple third-party services
* The importance of user experience in security applications

## What's next for Secure Watch
Future enhancements we're planning:

### 1. Advanced AI Features
* Person identification and recognition
* Object tracking across multiple cameras
* Behavioral pattern analysis

### 2. Enhanced Security
* End-to-end encryption
* GDPR compliance tools
* Advanced access control

### 3. Smart Home Integration
* Integration with popular smart home platforms
* Automated response actions
* Voice assistant compatibility

Our vision is to make Secure Watch the go-to platform for intelligent video surveillance, making security monitoring more efficient and effective for everyone.

---

## Getting Started

This guide will walk you through setting up and running Secure Watch on your local machine.

### Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v18 or higher) - [Download here](https://nodejs.org/)
- **npm** or **yarn** package manager
- **Git** - [Download here](https://git-scm.com/)

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
cd Treehacks2025
```

### Step 2: Install Dependencies

Install all required npm packages:

```bash
npm install
```

This will install all dependencies listed in `package.json`, including Next.js, React, Supabase, and other required libraries.

### Step 3: Set Up Environment Variables

Create a `.env.local` file in the root directory of the project:

```bash
touch .env.local
```

Add the following environment variables to `.env.local`:

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Google Gemini API (for video analysis)
GOOGLE_API_KEY=your_google_gemini_api_key
GEMINI_API_KEY=your_google_gemini_api_key

# OpenAI API (for chat assistant)
OPENAI_API_KEY=your_openai_api_key

# Resend API (for email notifications)
RESEND_API_KEY=your_resend_api_key
```

#### How to Get API Keys:

1. **Supabase Setup:**
   - Go to [https://app.supabase.com](https://app.supabase.com)
   - Create a new project or use an existing one
   - Navigate to **Settings** → **API**
   - Copy the `Project URL` and `anon public` key
   - Paste them into your `.env.local` file

2. **Google Gemini API Key:**
   - Go to [https://makersuite.google.com/app/apikey](https://makersuite.google.com/app/apikey)
   - Create a new API key
   - Copy the key and add it to `.env.local` as both `GOOGLE_API_KEY` and `GEMINI_API_KEY`

3. **OpenAI API Key:**
   - Go to [https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)
   - Sign in or create an account
   - Create a new API key
   - Copy the key and add it to `.env.local`

4. **Resend API Key:**
   - Go to [https://resend.com/api-keys](https://resend.com/api-keys)
   - Sign up or log in
   - Create a new API key
   - Copy the key and add it to `.env.local`

### Step 4: Set Up Supabase Database

1. In your Supabase project dashboard, go to **SQL Editor**
2. Create the necessary tables for user authentication (Supabase handles this automatically for auth)
3. Ensure Row Level Security (RLS) policies are configured if needed

> **Note:** The app uses Supabase's built-in authentication, so basic user tables are created automatically when you enable authentication in your Supabase project.

### Step 5: Run the Development Server

Start the Next.js development server:

```bash
npm run dev
```

The application will be available at [http://localhost:3000](http://localhost:3000)

### Step 6: Access the Application

1. Open your browser and navigate to `http://localhost:3000`
2. You should see the Secure Watch landing page
3. Click **Get Started** to sign in or create an account

### Step 7: Build for Production (Optional)

To create a production build:

```bash
npm run build
npm start
```

This will create an optimized production build and start the production server.

---

## Project Structure

```
Treehacks2025/
├── app/                    # Next.js app directory
│   ├── api/               # API routes
│   ├── pages/             # Application pages
│   ├── components/        # React components
│   └── layout.tsx         # Root layout
├── components/            # Shared components
├── utils/                 # Utility functions
├── public/                # Static assets
│   ├── videos/           # Sample videos
│   └── bounding_boxes/    # Bounding box data
├── scripts/               # Python scripts for data generation
└── .env.local            # Environment variables (create this)
```

---

## Troubleshooting

### Common Issues:

1. **"Environment variables not found" error:**
   - Ensure `.env.local` exists in the root directory
   - Verify all required environment variables are set
   - Restart the development server after adding environment variables

2. **"Module not found" errors:**
   - Run `npm install` again to ensure all dependencies are installed
   - Delete `node_modules` and `package-lock.json`, then run `npm install`

3. **Supabase connection issues:**
   - Verify your Supabase URL and anon key are correct
   - Check that your Supabase project is active
   - Ensure your Supabase project has authentication enabled

4. **API key errors:**
   - Verify all API keys are valid and have not expired
   - Check that you have sufficient API credits/quota
   - For Google Gemini, ensure the API is enabled in your Google Cloud Console

5. **Port already in use:**
   - If port 3000 is already in use, Next.js will automatically use the next available port
   - You can also specify a custom port: `npm run dev -- -p 3001`

---

## Features Overview

Once the application is running, you can:

1. **Real-time Stream Analysis:**
   - Navigate to `/pages/realtimeStreamPage`
   - Allow camera access when prompted
   - Click "Start Analysis" to begin real-time monitoring

2. **Upload Video for Analysis:**
   - Navigate to `/pages/upload`
   - Upload an MP4 video file
   - Wait for analysis to complete
   - View detected events and timestamps

3. **View Saved Videos:**
   - Navigate to `/pages/saved-videos`
   - Browse previously analyzed videos
   - Click on any video to view detailed analysis

4. **View Statistics:**
   - Navigate to `/pages/statistics`
   - See AI-generated summaries and charts
   - Export data to CSV

---

## Additional Notes

- The application uses browser-based video processing, so ensure you're using a modern browser (Chrome, Firefox, Safari, or Edge)
- For best performance, use a device with a good GPU for video processing
- Some features require camera/microphone permissions - ensure you grant these when prompted
- The application stores video data in browser localStorage, so saved videos are local to your browser