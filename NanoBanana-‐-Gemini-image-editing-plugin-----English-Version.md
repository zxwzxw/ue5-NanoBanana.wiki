📝 Introduction
NanoBanana is an AI-powered image editing plugin developed for Unreal Engine 5.6. It integrates Google's Gemini AI model, enabling you to edit images directly within the engine editor using natural language commands.
🎯 Key Features

AI-Powered Editing: Use natural language to describe desired edits
Multiple Edit Modes:

Local Edit: Precisely edit specific areas of an image
Apply Filter: Apply effects to entire image
Global Adjust: Adjust overall image properties
Generate New: Create entirely new images from descriptions


Viewport Capture: Directly capture UE editor viewport content for editing
Comparison View: Overlay original and edited images with adjustable opacity
Sequential Editing: Use previous edit results as input for next edit

🚀 Quick Start
1. Install Plugin

Copy the NanoBanana folder to your project's Plugins directory
Restart Unreal Engine
Enable NanoBanana plugin in the Plugin Manager

2. Get Gemini API Key

Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
Create a new API key
Copy the key for later use

3. Open Editor

Method 1: Click "Window" → "Gemini Image Editor" in top menu
Method 2: Find "Gemini Editor" button in toolbar

📖 Usage Guide
Initial Setup

Enter API Key

Input your Gemini API key in "API Key Settings" section
Click "Validate" to verify key validity
Key is automatically saved for future sessions



Load Image
Three ways to load images:

Load Image: Load from local file (supports PNG, JPG, BMP)
Capture Viewport: Capture current editor viewport
Screenshot (F9): Use UE's high-resolution screenshot feature

Edit Image

Select Edit Mode

Local Edit:

After selecting, click on the image area you want to edit
System displays click coordinates
Enter edit description, e.g., "remove blemishes", "whiten teeth"


Apply Filter:

Enter filter description, e.g., "add vintage effect", "blur background"


Global Adjust:

Enter adjustment description, e.g., "increase brightness", "enhance contrast"


Generate New:

No image needed, directly enter description to generate new content




Enter Edit Instructions
Type your desired edit effect in the text box, such as:

"Remove people from background"
"Change sky to sunset"
"Add a smile"
"Fix scratches"


Execute Edit
Click "Execute Edit" button and wait for AI processing

View Results

Normal View: Results display automatically after editing
Comparison View:

Click "Show Overlay" to enable overlay comparison
Use slider to adjust result image opacity (0-100%)
Clearly compare before/after differences



Save Results
Click "Save Result" to save edited image locally
Sequential Editing (Retain Mode)

Check "Retain" checkbox
In this mode, current edit result automatically becomes input for next edit
Ideal for complex multi-step editing tasks

💡 Pro Tips

Be Clear and Specific

❌ "Make it look better"
✅ "Remove facial freckles, brighten skin, add natural glow"


Precise Positioning for Local Edits

Click exact location to edit
System processes based on click position


Use Sequential Editing Wisely

Break complex edits into steps
Focus on one improvement per step


Leverage Comparison Feature

Adjust opacity to better view detail changes
Helps evaluate edit effectiveness



⚠️ Important Notes

Keep your API key secure, don't share with others
Large image editing may require longer processing time
Ensure stable internet connection
Edit results depend on AI interpretation, may require multiple attempts