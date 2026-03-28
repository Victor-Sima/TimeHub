# TuneHub - Music Web Application

## Project Overview

TuneHub is an ASP.NET Core MVC web application for managing and playing music tracks. The application allows users to view songs, create playlists, and like their favorite songs.

## Technology Stack

- **Framework**: ASP.NET Core 9.0 MVC
- **Language**: C#
- **Database**: SQL Server
- **ORM**: Entity Framework Core 9.0

## Project Structure

```
TuneHub/
├── Controllers/
│   └── SongsController.cs      # Song management controller
├── Models/
│   ├── User.cs                 # User model
│   ├── Song.cs                 # Song model
│   ├── Playlist.cs             # Playlist model
│   ├── PlaylistSong.cs         # Many-to-Many relationship (Playlist-Song)
│   └── UserLikedSong.cs        # Many-to-Many relationship (User-Song)
├── Data/
│   └── TuneHubDbContext.cs     # Database context
├── Views/
│   └── Songs/
│       ├── Index.cshtml        # List all songs
│       ├── Create.cshtml       # Create new song
│       ├── Edit.cshtml         # Edit song
│       ├── Details.cshtml      # Song details
│       └── Delete.cshtml       # Delete song
├── appsettings.json            # Configuration (including DB connection)
└── Program.cs                  # Application entry point & DI configuration
```

## Database Configuration

### Connection String (appsettings.json)

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=192.168.130.198\\SQLEXPRESS,1433;Database=TuneHubDB;User Id=VS;Password=Admin;TrustServerCertificate=True;"
}
```

**Important**: Before running the application, ensure:
1. The SQL Server is accessible at `192.168.130.198`
2. The login credentials (User Id: VS, Password: Admin) are valid
3. The SQL Server allows remote connections on port 1433

## Models

### User
- `Id`: Unique identifier
- `Username`: User's name
- `PersonalPlaylists`: Playlists created by the user
- `LikedSongs`: Songs liked by the user

### Song
- `Id`: Unique identifier
- `Title`: Song title
- `Artist`: Artist name
- `FilePath`: Path to the audio file
- `PlaylistSongs`: Relationship with playlists
- `LikedByUsers`: Users who liked this song

### Playlist
- `Id`: Unique identifier
- `Name`: Playlist name
- `UserId`: Foreign key to User
- `User`: Navigation property
- `PlaylistSongs`: Songs in the playlist

### PlaylistSong (Join Table)
- `PlaylistId`: Foreign key to Playlist
- `SongId`: Foreign key to Song
- Composite primary key (PlaylistId, SongId)

### UserLikedSong (Join Table)
- `UserId`: Foreign key to User
- `SongId`: Foreign key to Song
- Composite primary key (UserId, SongId)

## Database Setup

### Step 1: Verify Database Connection

Ensure your SQL Server is configured correctly and accessible. Update the connection string in `appsettings.json` if needed.

### Step 2: Apply Migrations

Run the following commands in the terminal:

```bash
# Add migration (already done)
dotnet ef migrations add InitialCreate

# Update database
dotnet ef database update
```

If you encounter login errors, verify:
- SQL Server is running
- The username and password are correct
- The server allows SQL Server authentication
- Network connectivity to 192.168.130.198:1433

### Alternative: Manual Database Creation

If automatic migration fails, you can manually create the database:

```sql
CREATE DATABASE TuneHubDB;
```

Then run the migration again.

## Running the Application

```bash
dotnet run
```

The application will start on `https://localhost:7000` or `http://localhost:5000`.

Navigate to `/Songs` to access the song management page.

## Features

### Current Implementation
- ✅ View all songs in a table format
- ✅ Add new songs
- ✅ Edit existing songs
- ✅ View song details
- ✅ Delete songs
- ✅ Responsive UI with Bootstrap

### Future Enhancements (from requirements)
- 🎵 Music playback functionality
- 🎯 Recommendation system
- 👥 Playlist subscriptions
- ❤️ Like system for songs
- 📤 Music upload feature
- 🔐 User authentication and authorization
- 🎨 Improved UI/UX

## Controller Actions

### SongsController

| Action | HTTP Method | Description |
|--------|-------------|-------------|
| Index | GET | Display list of all songs |
| Details | GET | Show details of a specific song |
| Create | GET/POST | Form to add a new song |
| Edit | GET/POST | Form to edit an existing song |
| Delete | GET/POST | Confirmation and deletion of a song |

## Views

All views use Razor syntax with Bootstrap 5 for styling:

- **Index**: Displays songs in a table with action buttons
- **Create/Edit**: Forms with validation
- **Details**: Read-only view of song information
- **Delete**: Confirmation dialog

## Dependency Injection

The application uses ASP.NET Core's built-in dependency injection:

```csharp
// In Program.cs
builder.Services.AddDbContext<TuneHubDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));
```

## Next Steps

1. **Fix Database Connection**: Update the connection string with valid credentials
2. **Apply Migration**: Run `dotnet ef database update`
3. **Add Sample Data**: Create initial songs for testing
4. **Test CRUD Operations**: Verify all song management features
5. **Implement Additional Features**: Add playlists, likes, and user management

## Troubleshooting

### Database Connection Error
- Verify SQL Server is running
- Check connection string credentials
- Ensure SQL Server allows remote connections
- Verify firewall settings allow port 1433

### Migration Errors
- Ensure EF Core tools are installed
- Check that the connection string is correct
- Verify database permissions

## License

This project is for educational purposes.
