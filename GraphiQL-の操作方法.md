### 欠けてるアルバムを追加したい
```graphql
mutation {
  upsertAlbum(input: {
    appleMusicIds: ["409312178"],
  }) {
    albums {
      id
      releaseDate
      appleMusicAlbum	{
        id
        name
      }
      itunesAlbum	{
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