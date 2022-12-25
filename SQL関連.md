## 今年配信のアルバム数

```sql
SET @rownum=0;
select CONCAT(@rownum:=@rownum+1, '位 ', t2.name, ' video-game-music.net/albums/', t1.id)
from (
  select REPLACE(page_location, '/albums/', '') as id
  from page_view_logs
  where page_location like '/albums/%'
  group by page_location
  having count(*) > 50
  order by count(*) desc
) t1
inner join (
  select al.id, ap.name
  from apple_music_albums as ap inner join albums as al on ap.album_id = al.id
  where al.status = 1 and ap.release_date >= '2022-01-01' and ap.release_date <= '2022-12-31'
) t2
on t1.id = t2.id;
```

## 今年の人気アルバム

```
SET @rownum=0;
select CONCAT(@rownum:=@rownum+1, '位 ', tt2.name, ' video-game-music.net/albums/', tt1.id) from
(
  select t1.id as id, t1.popularity + t2.popularity as popularity from (
    select REPLACE(page_location, '/albums/', '') as id, count(*) * 100 as popularity
    from page_view_logs
    where page_location like '/albums/%'
    group by page_location
    having count(*) > 5
    order by count(*) desc
  ) t1 inner join (
    select favorable_id as id, count(*) * 1000 as popularity from favorites
    where favorable_type = 'Album' and created_at >= '2022-01-01' and created_at <= '2022-12-31'
    group by favorable_id
  ) t2 on t1.id = t2.id
  order by t1.popularity asc
) tt1 inner join (
  select al.id as id, ap.name as name
  from apple_music_albums as ap inner join albums as al on ap.album_id = al.id
  where al.status = 1 and ap.release_date >= '2022-01-01' and ap.release_date <= '2022-12-31'
) tt2 on tt1.id = tt2.id
```