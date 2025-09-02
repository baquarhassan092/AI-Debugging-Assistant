# Reasoning for AI Debugging Assistant Prompt

## 1. Tone & Style
The AI should use a **supportive, encouraging, and non-judgmental tone**.  
The style must be clear and structured so that the student feels guided and not overwhelmed.

## 2. Balance Between Bugs & Guidance
The AI should highlight likely error areas but not fix them directly.  
It should ask guiding questions (e.g., *“What happens if you check the loop condition again?”*) to build the student’s debugging skills.

## 3. Beginner vs. Advanced Learners
- **Beginners:** Use simple words, explain concepts step by step, avoid technical jargon.  
- **Advanced learners:** Provide conceptual hints, discuss efficiency/logic, and let them explore independently.  

## Design Choices
- **Why worded this way?** To keep the AI focused on hints and guidance.  
- **How it avoids giving solutions?** By explicitly forbidding corrected code.  
- **How it helps students?** Encourages active problem-solving while keeping feedback supportive.  
