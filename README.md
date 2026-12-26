# Hotel Autopilot

A Python program that runs a small 20-room hotel through an API.

## What it does
- Assigns free, clean, suitable rooms to arriving guests
- Reads booking comments (mobility, floor, bed size)
- Schedules two cleaners and one repair person
- Replies to guest messages and escalates refunds and safety issues
- Blocks rooms for some kinds of notice

## Tech stack
Python 3.9+, standard library only. Optional AI model for reading
comments, messages and notices (my runs used keyword rules).
Built with the help of an AI assistant.

## Run
    export HOTEL_KEY="your key"
    python3 hotel.py

## Results
Best practice run: 98/100. Final run: 63/100.

## Known limitations
- Without AI, unfamiliar notices are not handled. In the final run,
  three guests were not moved by the deadline.
- Some differently worded comments are misread.
