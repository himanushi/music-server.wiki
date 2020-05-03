### アーティストを追加または更新したい
```graphql
mutation upsertArtist {
  upsertArtist(input: {
    name: "植松伸夫",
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

### アルバムを追加または更新したい
```graphql
mutation upsertAlbum {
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

### ステータスを変更したい(Artist, Album, Track のみ)
```graphql
mutation changeStatus {
  changeStatus(input: {
    id: "id",
    status: PENDING
  }){
    model {
      __typename
      ... on Artist {
        name
        status
      }
      ... on Album {
        name
        status
      }
      ... on Track {
        name
        status
      }
    }
  }
}
```

### 複数アルバムを単一アルバムへ統合する
albumIdsForSpotify または albumIdsForAppleMusic のどちらかに入力する
```graphql
mutation compactAlbum {
  compactAlbum(input: {
    name: "オリジナル・サウンドトラック 風の伝説ザナドゥ",
    albumIdsForSpotify: ["abm171ce33efd7d4", "abm171ce340ea0af", "abm171ce342b32b9"],
    albumIdsForAppleMusic: ["abm171ce33efd7d4", "abm171ce340ea0af", "abm171ce342b32b9"],
  }) {
    album {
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