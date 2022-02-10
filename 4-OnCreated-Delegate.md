## The Problem
There might be types that are so complicated that even a powerful table is not able to define them completely.

## A Playlist Sample
Here is an example scenario:
You want to create a playlist that allows you the play music in a specific order. The playlist can contain the same music multiple times.
You could business model the objects like this:
```C#
public class Music {
    public int Id { get; set; }
    public string Title { get; set; }
    // Other properties
}

public class Playlist {
    public int Id { get; set; }
    public string Name { get; set; }
    public ICollection<Music> Musics { get; set; }
}
```
But if you are using SQL storage, you could define your entity model  like this:
```C#
public class MusicEntity {
    [Key]
    public int Id { get; set; }
    public string Title { get; set; }
    // Other properties
}

public class PlaylistMusicEntity {
    [Key]
    public int PlaylistId { get; set; }
    public Playlist Playlist { get; set; }

    [Key]
    public int Order { get; set; }

    public int MusicId { get; set; }
    public Music Music { get; set; }
}

public class Playlist {
    [Key]
    public int Id { get; set; }

    public string Name { get; set; }

    public ICollection<PlaylistMusic> PlaylistMusics { get; set; }
}
```
That is a different kind of many-to-many relationship that allows the music to be repeated and the order of the music in the playlist becomes the second key of the relationship.
