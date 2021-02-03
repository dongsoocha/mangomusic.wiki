```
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
      },
      68: {
        id: 68,
        name: "Lohn Jegend",
      }
    },
    albums: {
      25: {
        id: 25,
        artist_id: 68,
        album_name: "Bigger Love",
        recording_date: "June 19, 2020",
    },
    songs: {
      76: {
        id: 76,
        name: "Actions",
        album_id: 25,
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