# Collaborative Whiteboard

A real-time collaborative drawing application built with .NET 10, allowing
multiple users to draw, sketch, and interact on a shared whiteboard over a TCP
network connection.

## 📝 About

This project implements a client-server architecture for real-time collaborative
drawing. Multiple clients can connect to a central server and see each other's
drawings in real-time. The application supports various drawing tools, shapes,
and colors, making it perfect for collaborative brainstorming, remote teaching,
or visual communication.

## ✨ Features

### Drawing Tools

- **Brush**: Freehand drawing with adjustable size
- **Geometric Shapes**: Circle, Square, Rectangle, Triangle
- **Eraser**: Remove unwanted drawings
- **Pointer**: Select and move existing shapes
- **Color Picker**: Multiple color options
- **Adjustable Brush Size**: Slider control for stroke width
- **Clear Canvas**: Remove all drawings at once

### Networking

- **TCP-based Communication**: Reliable message delivery with length-prefixed
  framing
- **Real-time Synchronization**: All drawing events are instantly broadcast to
  connected clients
- **Multi-client Support**: Unlimited simultaneous connections
- **Connection Management**: Manual connect/disconnect controls
- **Network Interface Display**: Server shows all available LAN IP addresses

### Additional Features

- **Export to PDF**: Save your collaborative work as a PDF document
- **Export to PNG**: Save canvas as an image file
- **Connection Status**: Visual indicators for connection state
- **Responsive UI**: Modern WPF interface with intuitive controls

## 🏗️ Architecture

The project consists of three main components:

### 1. DrawingServer (Server)

- TCP server listening on port 5266 (default)
- Manages all client connections using `TcpConnectionManager`
- Broadcasts drawing events to all connected clients (except sender)
- Displays server network interfaces and connection logs
- Thread-safe client connection handling with semaphore-based write
  synchronization

### 2. DrawingClient (Client)

- WPF-based graphical user interface
- TCP client for connecting to the server
- Real-time drawing canvas with multiple tools
- Export functionality (PDF and PNG)
- Manual connection controls with IP and port input

### 3. DrawingShared (Shared)

- Shared data models between client and server
- `DrawEvent`: Represents drawing actions (draw, clear, erase)
- `ShapeType`: Enumeration of available shapes
- `EventType`: Types of drawing events

## 🛠️ Tech Stack

- **.NET 10**: Latest .NET framework
- **C# 14.0**: Modern C# language features
- **WPF (Windows Presentation Foundation)**: Rich UI framework for the client
- **TCP Sockets**: Low-level network communication
- **JSON Serialization**: Message format for drawing events
- **PdfSharp**: PDF generation library
- **Async/Await**: Asynchronous programming for responsive UI and efficient I/O

## ✅ Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) or later
- Windows OS (for WPF client)
- Visual Studio 2022 (or later) or any compatible IDE

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/huzaifashahid2003/Network_Programming_Project.git
cd Network_Programming_Project
```

### 2. Build the Solution

Open the solution in Visual Studio or use the .NET CLI:

```bash
dotnet build
```

### 3. Run the Server

Navigate to the server directory and run:

```bash
cd DrawingServer
dotnet run
```

The server will display available network interfaces and their IP addresses.
Note the IP address you want clients to connect to.

**Server Output Example:**

```
===================================================
  COLLABORATIVE DRAWING TCP SERVER
===================================================

Available Network Interfaces:
--------------------------------
  - Ethernet  : 192.168.1.100
  - Wi-Fi     : 192.168.1.101
--------------------------------

Starting TCP Server on port 5266...
Server started successfully!
Listening on port 5266
Clients can connect using: <SERVER_LAN_IP>:5266
```

### 4. Run the Client(s)

Open a new terminal/command prompt and navigate to the client directory:

```bash
cd DrawingClient
dotnet run
```

Or run the executable directly after building.

### 5. Connect to Server

1. In the client application, enter the server IP address (from step 3)
2. Enter the port number (default: 5266)
3. Click the **Connect** button
4. The status bar will show "Connected" in green when successful
5. Start drawing! Your drawings will be visible to all connected clients

## 📚 Usage Guide

### Drawing Tools

1. **Brush**: Select from the tool dropdown, click and drag to draw freehand
2. **Shapes** (Circle, Square, Rectangle, Triangle): Select tool, click and drag
   to create
3. **Eraser**: Click or drag over shapes to remove them
4. **Pointer**: Click on shapes to select and drag them to move
5. **Color Picker**: Choose from available colors
6. **Brush Size**: Adjust the slider for stroke thickness

### Connection Controls

- **Server IP**: Enter the IP address shown by the server
- **Port**: Enter the server port (default: 5266)
- **Connect**: Establish connection to the server
- **Disconnect**: Close connection to the server

### Export Functions

- **Export to PDF**: Click to save the current canvas as a PDF document
- **Export to PNG**: Click to save the current canvas as a PNG image

### Canvas Controls

- **Clear Canvas**: Removes all drawings (synchronized across all clients)

## 🌐 Network Protocol

The application uses a custom TCP protocol with message framing:

### Message Format

```
[4-byte length prefix (big-endian)][JSON payload]
```

### Frame Structure

1. **Length Prefix** (4 bytes): Size of the JSON message in bytes
2. **Payload**: UTF-8 encoded JSON string containing the `DrawEvent`

### Example DrawEvent JSON

```json
{
  "Type": 0,
  "Shape": 0,
  "StartX": 100.5,
  "StartY": 200.3,
  "EndX": 150.2,
  "EndY": 250.8,
  "Color": "#FF5733",
  "Width": 3.0
}
```

### Event Types

- `Draw` (0): Standard drawing action
- `Clear` (1): Clear the entire canvas
- `Erase` (2): Erase at specific coordinates

### Shape Types

- `Brush` (0): Freehand drawing
- `Circle` (1): Circle shape
- `Square` (2): Square shape
- `Rectangle` (3): Rectangle shape
- `Triangle` (4): Triangle shape
- `Pointer` (5): Selection tool
- `Eraser` (6): Eraser tool

## ⚙️ Configuration

### Server Configuration

- **Default Port**: 5266 (can be modified in `Program.cs`)
- **Max Message Size**: 1 MB per message
- **Connection Timeout**: Handled by TCP keepalive

### Client Configuration

- **Server IP**: Configurable via UI
- **Server Port**: Configurable via UI
- **Auto-connect**: Disabled (manual connection required)

## 📁 Project Structure

```text
Network_Programming_Project/
  DrawingServer/
    Program.cs                         # Server entry point and client handling
    WebSocketConnectionManager.cs      # TCP connection management
    DrawingServer.csproj               # Server project file
  DrawingClient/
    MainWindow.xaml                    # WPF UI layout
    MainWindow.xaml.cs                 # Client logic and event handlers
    App.xaml                           # Application definition
    App.xaml.cs                        # Application entry point
    AssemblyInfo.cs                    # Assembly metadata
    DrawingClient.csproj               # Client project file
  DrawingShared/
    DrawEvent.cs                       # Shared data models
    Class1.cs                          # Additional shared classes
    DrawingShared.csproj               # Shared library project file
  .gitignore                           # Git ignore rules
  README.md                            # This file
```

## 🛠️ Troubleshooting

### Connection Issues

**Problem**: Client cannot connect to server

- Verify the server is running and displaying "Server started successfully"
- Check the IP address is correct (use the one displayed by the server)
- Ensure the port number matches (default: 5266)
- Check firewall settings - allow TCP connections on the server port
- Ensure both client and server are on the same network (for LAN connections)

**Problem**: "Connection Lost" message appears

- Server may have been stopped
- Network connection may have been interrupted
- Click "Disconnect" and "Connect" again to reconnect

### Drawing Issues

**Problem**: Drawings not appearing on other clients

- Verify all clients are connected (check status bar shows "Connected" in green)
- Ensure the server console shows all expected client connections
- Try disconnecting and reconnecting the client

**Problem**: Shapes cannot be moved with Pointer tool

- Ensure "Pointer" is selected in the tool dropdown
- Click directly on the shape (not empty space)
- Selected shapes will highlight in blue

### Export Issues

**Problem**: PDF export fails

- Ensure PdfSharp NuGet package is properly installed
- Check you have write permissions in the target directory
- Try exporting to a different location

**Problem**: PNG export fails

- Verify the canvas contains drawable content
- Check available disk space
- Ensure file path is valid

## 🤝 Contributing

Contributions are welcome! Here are some ways you can contribute:

1. Report bugs and issues
2. Suggest new features or enhancements
3. Submit pull requests with improvements
4. Improve documentation

### Development Guidelines

- Follow C# coding conventions
- Maintain async/await patterns for network operations
- Ensure thread-safety for shared resources
- Add XML documentation comments for public APIs
- Test with multiple clients before submitting

## 📜 License

This project is part of a Network Programming course assignment.

## 👤 Authors

- [Huzaifa Shahid](https://github.com/huzaifashahid2003)
- Contributors welcome!

## 🙏 Acknowledgments

- Built as part of Network Programming coursework
- Uses PdfSharp library for PDF generation
- Inspired by collaborative whiteboard applications

## 📬 Contact

For questions or support, please open an issue on the
[GitHub repository](https://github.com/irtezaofficial/Collaborative-Whiteboard).

---

**Note**: This is a course project demonstrating TCP networking and real-time
collaboration concepts. For production use, consider adding:

- Authentication and authorization
- Encryption (TLS/SSL)
- Persistent storage
- User presence indicators
- Drawing history and undo/redo
- Room/session management
- WebSocket support for web clients
