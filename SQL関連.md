## 今年配信のページビュー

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