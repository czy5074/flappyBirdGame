# Flappy Bird Game

A browser-based Flappy Bird clone built with ASP.NET Core Razor Pages and HTML5 Canvas.

## Gameplay

- **Objective:** Navigate the bird through gaps between pipes without colliding.
- **Controls:** Press **Space**, **Click**, or **Tap** (mobile) to flap.
- **Scoring:** +1 point for each pipe pair cleared. Best score is saved locally.

## Tech Stack

- **Backend:** ASP.NET Core (.NET 10) Razor Pages
- **Frontend:** HTML5 Canvas, vanilla JavaScript
- **Styling:** Inline CSS (no external game libraries)

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)

## Getting Started

```bash
# Clone the repository
git clone <repository-url>
cd FlappyBirdGame

# Run the application
dotnet run
```

Open **http://localhost:5279** in your browser.

## Project Structure

```
FlappyBirdGame/
├── Pages/
│   ├── Index.cshtml          # Game page (canvas + game logic)
│   ├── Index.cshtml.cs
│   ├── Shared/
│   │   └── _Layout.cshtml    # Default layout
│   └── ...
├── wwwroot/                  # Static assets
├── Program.cs                # App entry point
└── FlappyBirdGame.csproj     # Project file
```

## Game Features

- Animated bird with wing flapping and rotation
- Procedurally generated pipes with randomized gaps
- Scrolling ground and drifting clouds
- Score display with persistent best score (localStorage)
- Start, playing, and game-over screens

## License

This project is for educational purposes.
