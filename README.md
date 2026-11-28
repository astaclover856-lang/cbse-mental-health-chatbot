# My Safe Place: A Mental Health Chatbot
 
*"Sometimes, being heard is the first step to healing."*
 
We're four students who built this chatbot as our CBSE AI project. We picked this topic because we see stress, anxiety and loneliness around us every day: before exams, after a bad day at home, or just when things feel too heavy to talk about. Many of us don't reach out, maybe because we're scared of being judged or don't know who to talk to.
 
We wanted to make something small that could listen. You can open this chatbot at any time and say how you feel, and it will reply kindly without judging you. It isn't a therapist and it won't fix everything. It's somewhere to start.
 
## Why we made this
 
Students are under a lot of pressure: academics, family expectations, friendships and peer pressure. Talking to someone about it can still be hard. Counsellors aren't always available, help can be expensive, and there's still stigma around saying "I'm not okay."
 
So we asked ourselves whether AI could be used for something gentle. We weren't trying to replace real people. We wanted to make a comforting first step, and to remind people that what they feel is valid and that help exists.
 
## How it works
 
The idea is simple. You type a message, and the chatbot reads it for words that suggest you might be struggling, like *stressed*, *anxious*, *lonely*, *hopeless*, *crying*, *overwhelmed* or *family problems*.
 
If it finds one of these, it replies with something encouraging, such as:
 
> Your feelings are valid. You don't have to go through this alone. Treat me as your safe space.
 
If it doesn't, it gently asks you to keep talking:
 
> I'm here to listen. How are you feeling?
 
The replies are picked at random from a list we wrote ourselves, so the conversation feels a little less robotic. You can keep chatting for as long as you like, and type `quit` when you're done.
 
Here's what a short conversation looks like:
 
```
Mental Health Support Bot: Hi! I'm here to chat and support you. Type 'quit' to exit.
You: I feel so stressed about my exams
Mental Health Support Bot: You have handled so much before, you are so strong and I believe in you.
You: I went to school today
Mental Health Support Bot: Tell me more about what's on your mind.
You: quit
Mental Health Support Bot: Take care! Reach out if you need support anytime.
```
 
## Trying it yourself
 
All you need is Python 3. There's nothing extra to install, because the bot only uses Python's built-in `random` and `re` modules.
 
1. Copy the code from `Code for Mental Health Chatbot.docx` into a file called `chatbot.py`.
2. Word sometimes turns straight quotes into curly ones (“ ”). Change them back to normal quotes (" "), or Python will complain.
3. Open a terminal in that folder and run:
```
python chatbot.py
```
 
Then just start typing.
 
## What's in this repository
 
- `Code for Mental Health Chatbot.docx`: the Python code for the chatbot
- `ai_mental_health_project.pptx`: our presentation, covering what mental health is, the common signs of struggling, the problem we set out to solve, how the bot works and where we'd like to take it next
- `README.md`: what you're reading now
## What we learned along the way
 
While building this, we got a basic, hands-on idea of Natural Language Processing: how a computer can pick out meaning from the words people type. We used regular expressions to match whole words only, so that "sad" doesn't accidentally match part of a longer word. Our presentation also covers Machine Learning and Computer Vision, two other areas of AI that could make a future version much smarter.
 
## Where we'd like to take it
 
Right now the chatbot only looks for keywords, and we know it can't really understand people. If we keep working on it, we'd love to:
 
- use a trained model so the replies feel more personal and accurate
- add mood tracking, so someone can see how they've been feeling over time
- bring it to a mobile app, or even wearable devices
- recognise when someone might be in serious danger and immediately share helpline details
## Please remember
 
This is a school project, not a medical tool. It can't diagnose anything, and it should never take the place of a real person. If you're going through a hard time, please talk to someone you trust, like a parent, a teacher, a friend or your school counsellor.
 
If you're in India, you can call **Tele-MANAS**, the Government of India's free mental health helpline. It's open 24 hours a day on **14416** or **1-800-891-4416**. In an emergency, call **112**.
 
You're not alone.
 
## The team
 
Made with care by Kavita Sharma, Kratica Gari, Krisha Bhatia and Vedanshi Sharma.
 
*Today, a chatbot. Tomorrow, emotionally stronger students.*
 
