# Commute Task Planner

Commute Task Planner is a Python project that helps users manage their day around transit times and MTA service status. It is designed for people who rely on buses, trains, and rail service and want a better way to plan tasks without running late because of unpredictable transit.

## About the Project

This project combines a simple task manager with commute planning features. The goal is to reduce daily stress by helping users estimate when to leave, track what they need to do, and adjust their schedule when transit is delayed or disrupted.

This idea was inspired by real-life commuting stress, especially for riders who use the LIRR and other MTA services.

## Features

- Add and track daily tasks.
- Enter your arrival time and commute length.
- Get a suggested leave-by time.
- View basic transit status messages.
- Organize your day around your commute.

## Why I Built It

I built this project because many New York riders deal with unpredictable transit every day. When buses or trains are delayed, it becomes harder to manage time and avoid being late. This app is meant to make that process easier by combining task tracking with commute planning.

## How It Works

1. The user enters their name.
2. The user enters the time they need to arrive somewhere.
3. The user enters how long their commute usually takes.
4. The user enters transit status information.
5. The app calculates a suggested time to leave.
6. The app lists the user’s tasks for the day.

## Requirements

- Python 3.x

## How to Run

1. Download or clone the repository.
2. Open the project folder in your terminal.
3. Run the program with:

```bash
python main.py
```

If your file has a different name, replace `main.py` with your actual Python file.

## Example

```text
Commute Task Planner
--------------------
Enter your name: Arham
What time do you need to arrive? (HH:MM 24-hour): 08:00
How long is your commute in minutes?: 45
What is your transit status right now?: delayed

Leave by: 07:05
Transit note: Transit is disrupted. Leave earlier and reduce optional tasks.
```

## Future Improvements

- Connect to real MTA service data.
- Save tasks automatically.
- Add reminders and notifications.
- Build a web version with a better user interface.
- Store past commute patterns to improve planning.

## File Structure

```text
project-folder/
├── main.py
└── README.md
```

## License

This project is for educational use.

## Author

Created by Arham Usman
