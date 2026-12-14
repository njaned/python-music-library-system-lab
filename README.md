# Music Library System

A Python Object-Oriented Programming (OOP) project for managing individual tracks and tracking library-wide music analytics. Built as part of the Moringa School Software Engineering curriculum.

## Features

- **Song Representation:** Stores track-specific metadata (`name`, `artist`, and `genre`) on each `Song` instance.
- **Automated Library Analytics:** Uses class attributes and `@classmethod` triggers inside `__init__` to automatically update global statistics whenever a new `Song` is instantiated:
  - Total track counter (`Song.count`)
  - Unique lists of all artists (`Song.artists`) and genres (`Song.genres`)
  - Per-genre and per-artist track frequency dictionaries (`Song.genre_count` and `Song.artist_count`)

## Project Structure

```text
├── song.py          # Song class implementation with class attributes and class methods
├── test_song.py     # Pytest unit test suite verifying instance and class-level behavior
└── README.md        # Project documentation