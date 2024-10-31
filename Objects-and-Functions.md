# MyTube.YouTube
## `__init__(link)`
#### `link`: _string_

## Properties

### `videoId` — _string_

### `title` — _string_
Video title

### `author` — _string_
Channel name

### `description` — _string_
Video description

### `duration` — _integer_
Video duration in seconds

### `views` — _integer_
Video views count

### `likes` — _integer_
Video likes count

### `comments` — _integer_
Video comments count

### `upload_date` — _Datetime.datetime_

### `channel` — _MyTube.Channel_

### `thumbnail` — _MyTube.Thumbnail_

### `streams` — _MyTube.StreamsManager_

## Methods

### `download(video=None, audio=None)` — _MyTube.Downloader_
#### Initiates the download process for the video or audio<br>
##### `video`: _MyTube.Stream_ (optional) — Video stream object<br>
##### `audio`: _MyTube.Stream_ (optional) — Audio stream object
