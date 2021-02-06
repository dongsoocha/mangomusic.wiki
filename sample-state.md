```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "chubbibanana@mango.com",
      },
      2: {
        id: 2,
        email: "mangofan@mango.com",
      }
    },
    artists: {
      65: {
        id: 65,
        name: "Paty Kerry",
        description: "She’s the dream girl. The free spirit. The candy-coated pin-up and the well of inner strength. She’s a little Disney, a little Betty Boop. But she’s also an avatar for the modern female pop star in a post-Madonna world—the liberated woman who kicks open doors without knocking.",
      },
      68: {
        id: 68,
        name: "Lohn Jegend",
        description: "Magnetic, passionate and disarmingly suave, John Legend’s music is a reflection of the artist himself, whose radiant charisma has lit up the ’00s entertainment landscape. Legend is the first African-American EGOT winner, netting an Emmy, GRAMMYⓇ, Oscar, and Tony award",
      }
    },
    albums: {
      17: {
        id: 17,
        artistId: 65,
        albumName: "Teenage Dream",
        releaseDate: "August 24, 2010",
      },
      25: {
        id: 25,
        artistId: 68,
        albumName: "Bigger Love",
        releaseDate: "June 19, 2020",
    },
    songs: {
      76: {
        id: 76,
        albumId: 25,
        name: "Ooh Laa",
        trackNumber: 1,
      },
      77: {
        id: 77,
        albumId: 25,
        name: "Actions",
        trackNumber: 2,
      },
      78: {
        id: 78,
        albumId: 25,
        name: "I Do",

        trackNumber: 3,
      },
      79: {
        id: 79,
        albumId: 25,
        name: "One Life",
        trackNumber: 4,
      },
      80: {
        id: 80,
        albumId: 25,
        name: "Wild (with Gary Clark Jr.)",
        trackNumber: 5,
      }
    },
    playlists: {
      5: {
        id: 5,
        name: "Chill",
        userId: 1,
      },
      6 {
        id: 6,
        name: "Driving",
        userId: 1
      }
    },
    playlistSongs: {
      27: {
        id: 27,
        playlist_id: 5,
        song_id: 79,
      },
      34: {
        id: 34,
        playlist_id: 5,
        song_id: 80,
      }
    },
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
      login: ["Your Mango ID or password was incorrect."],
      searchBar: ["No results for query"],
    },
    session: { currentUserId: 42 }
}
```