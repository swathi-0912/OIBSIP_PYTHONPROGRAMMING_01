# OIBSIP_PYTHONPROGRAMMING_01
VOICE ASSISTANT

import speech_recognition as sr
import pyttsx3
import datetime
import webbrowser
import smtplib
import ssl

# Text-to-speech engine
engine = pyttsx3.init()

def speak(text):
    print(f"Assistant: {text}")
    engine.say(text)
    engine.runAndWait()

def listen():
    recognizer = sr.Recognizer()
    with sr.Microphone() as source:
        print("Listening...")
        audio = recognizer.listen(source)

    try:
        command = recognizer.recognize_google(audio)
        print(f"User: {command}")
        return command.lower()
    except sr.UnknownValueError:
        speak("Sorry, I couldn't understand.")
        return ""
    except sr.RequestError:
        speak("Connection issue.")
        return ""

def tell_time():
    current_time = datetime.datetime.now().strftime("%H:%M")
    speak(f"It's {current_time}")

def tell_date():
    current_date = datetime.datetime.now().strftime("%A, %B %d, %Y")
    speak(f"Today is {current_date}")

def send_email(recipient, message):
    try:
        sender_email = "youremail@gmail.com"
        sender_password = "your_app_password"

        context = ssl.create_default_context()
        with smtplib.SMTP_SSL("smtp.gmail.com", 465, context=context) as server:
            server.login(sender_email, sender_password)
            server.sendmail(sender_email, recipient, message)
            speak("Email sent successfully.")
    except Exception as e:
        speak("Failed to send email.")
        print(f"Error: {e}")

def search_web(query):
    speak(f"Searching for {query}")
    webbrowser.open(f"https://www.google.com/search?q={query}")

def process_command(command):
    command = command.lower()
    print(f"Processing command: {command}")

    if any(kw in command for kw in ["time", "what time", "tell me the time", "current time"]):
        tell_time()
    elif any(kw in command for kw in ["date", "day", "what's the date", "what day", "today"]):
        tell_date()
    elif "search" in command:
        query = command.replace("search", "").strip()
        if query:
            search_web(query)
        else:
            speak("What should I search for?")
            query = listen()
            search_web(query)
    elif "email" in command:
        speak("To whom should I send the email?")
        recipient = listen()
        speak("What's the message?")
        message = listen()
        send_email(recipient, message)
    elif any(greet in command for greet in ["hello", "hi", "hey"]):
        speak("Hello, Swathi. Ready when you are!")
    else:
        speak("I’m still learning that one!")

def main():
    speak("Advanced Assistant online.")
    while True:
        cmd = listen()
        if "stop" in cmd or "exit" in cmd or "shutdown" in cmd:
            speak("Shutting down. Talk to you soon!")
            break
        elif cmd:
            process_command(cmd)

if __name__ == "__main__":
    main()
