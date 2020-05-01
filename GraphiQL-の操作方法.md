### アーティスト追加したい
```graphql
mutation {
  upsertArtist(input: {
    appleMusicId: "id",
    spotifyId: "id"
  }){
    artists{
      name
      appleMusicArtists {
        name
      }
      spotifyArtists {
        name
      }
      albums {
        name
      }
    }
  }
}
```

### アルバムを追加したい
```graphql
mutation {
  upsertAlbum(input: {
    albumId: "id",
    appleMusicId: "id",
    spotifyId: "id"
  }) {
    albums {
      id
      releaseDate
      appleMusicAlbum {
        id
        name
      }
      itunesAlbum {
        id
        name
      }
      spotifyAlbum {
        id
        name
      }
    }
    error
  }
}
```