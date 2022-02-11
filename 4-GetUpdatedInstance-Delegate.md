## The Problem
There might be such complicated types that even a complicated table cannot define them thoroughly.

It is possible to use the onCreate delegate defined in the method to update the created instance after its creation.
In the CreateComplexInstance, the delegate will be called once after that instance is created.
In the CreateComplexSet, the delegate will be called for each item in the collection immediately after they are created.

## CreateComplexInstance Samples
* Here is simple call that only requires the created instance:
```C#
var result = table.CreateComplexInstance<SomeClass>(instance => {
    instance.SomeStringProperty = "Hello");
    return instance;
};
```
You must return the updated instance. That is required so you can also work with records with init-only properties.
This example updates a record:
```C#
var result = table.CreateComplexInstance<SomeRecord>(record => {
    return record with { SomeInitOnlyStringProperty = "Hello" };
};
```

* You can also access the deserialization context from the delegate:
```C#
var result = table.CreateComplexInstance<SomeClass>(_context, (instance, context) => {
    instance.SomeDecimalProperty = (decimal)context["SomeKey"];
    return instance;
});
```

* And you can also access the special `\_extra\_` key directly from the delegate:
```C#
var result = table.CreateComplexInstance<SomeClass>((instance, extras) => {
    instance.SomeIntegerProperty = int.Parse(extras["Number"]);
    return instance;
});
```
## CreateComplexSet Samples
* Here is simple call that allow you to access each created instance from the collection:
```C#
var list = table.CreateComplexSet<SomeClass>(instance => { 
    instance.SomeStringProperty = "Hello"; 
    return instance;
});
```
* You can also access the deserialization context from the delegate:
```C#
var list = table.CreateComplexSet<SomeClass>((instance, context) => { 
    instance.SomeDecimalProperty = (decimal)context["SomeKey"];
    return instance;
});
```
* And you can also access the `_index\_`, `_previous_`, and `\_extra\_` special keys directly from the delegate:
```C#
var list = table.CreateComplexInstance<SomeClass>((instance, context, index, previous, extras) => {
    instance.SomeIntegerProperty = int.Parse(extras["Number"]);
    instance.SomeReference = index > 0 ? previous[index - 1] : null; // This makes a reference to the element immediately before this on in the table
    return instance;
});
```

## A Playlist Sample
Here is an example scenario:
You want to create a playlist that allows you the play songs in a specific order. The playlist can contain the same song multiple times.
You could business model the objects like this:
```C#
public class Song {
    public int Id { get; set; }
    public string Title { get; set; }
    // Other properties
}

public class Playlist {
    public int Id { get; set; }
    public string Name { get; set; }

    // Other properties

    public ICollection<Song> Songs { get; set; }
}
```

But if you are using SQL storage, you will probably define your entity model like this:
```C#
public class SongEntity {
    [Key]
    public int Id { get; set; }
    public string Title { get; set; }

    // Other properties

    public ICollection<PlaylistSongEntity> SongPlaylists { get; set; } = new HashSet<PlaylistSongEntity>();
}

public class PlaylistSongEntity {
    [Key]
    public int PlaylistId { get; set; }
    public PlaylistEntity Playlist { get; set; }

    [Key]
    public int Order { get; set; }

    public int SongId { get; set; }
    public SongEntity Song { get; set; }
}

public class PlaylistEntity {
    [Key]
    public int Id { get; set; }
    public string Name { get; set; }

    // Other properties

    public ICollection<PlaylistSongEntity> PlaylistSongs { get; set; } = new HashSet<PlaylistSongEntity>();
}
```
That is an alternative kind of many-to-many relationship (derived from a dependent one-to-many) where the order of the song in the playlist becomes the second key of the relationship and allows the same song to be repeated as many times as needed.

Now, if you want to create a table with a list of playlists, each one with a different number of songs in it, you could use something like this:
```Gherkin
Given I have these songs
| Id | Name        |
| 1  | Some Song 1 |
| 2  | Some Song 2 |
| 3  | Some Song 3 |
And I have these playlists
| Id | !Songs    |
| 1  | 1,3,2     |
| 2  | 1,2,3,2,1 |
| 3  | 2         |
| 4  |           | # This one will have an empty collection
| 5  | 1,2,3     |
```

You could have step argument transformations defined once like:
```C#
    [StepArgumentTransformation]
    public static SongEntity[] AsSongs(Table table)
        => table.CreateComplexSet<SongEntity>().ToArray();

    [StepArgumentTransformation]
    public static PlaylistEntity[] AsPlaylists(Table table) =>
        table.CreateComplexSet<PlaylistEntity>((instance, context, _, _, extras) => SetPlaylistSongs(instance, context, extras)).ToArray();

    private static void SetPlaylistSongs(PlaylistEntity instance, IDictionary<string, object> context, IDictionary<string, string?> extras) {
        var existingSongs = (SongEntity[]) context["Songs"];
        instance.PlaylistSongs =
            extras["Songs"]?.Split(",")
                .Select(songId => existingSongs.First(song => song.Id == int.Parse(songId)))
                .Select((song, index) => GetPlaylistSong(instance, song, index))
                .ToHashSet() ?? new HashSet<PlaylistSongEntity>();
    }

    private static PlaylistSongEntity GetPlaylistSong(PlaylistEntity instance, SongEntity song, int index) =>
        new PlaylistSongEntity {
            PlaylistId = instance.Id,
            Playlist = instance,
            Order = index,
            SongId = song.Id,
            Song = song,
        };
```
And the scenario steps would be:
```C#
    [Given(@"I have these songs")]
    public void GivenIHaveTheseSongs(SongEntity[] songs) {
        _context["Songs"] = songs;

        // and do something else with the songs.
    }

    [Given(@"I have these playlists")]
    public void GivenIHaveThesePlaylists(PlaylistEntity[] playlists) {
        _context["Playlists"] = playlists;

        // and do something else with the playlists.
    }
```