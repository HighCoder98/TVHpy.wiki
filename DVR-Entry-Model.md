This project is using different models:

# DVR Entry Model
| Name          | Meaning           |
| -------- |-----------|
| uuid | UUID of the DVR Entry Model
| start | UNIX timestamp for start time
| start_extra | I think that should be the extra time configured for recordings, but this was empty every time
| start_real | UNIX timestamp for the real start time (start time + extra start time configured for recordings)
| stop | UNIX timestamp for stop time
| stop_extra | I think that should be the extra time configured for recordings, but this was empty every time
| stop_real | UNIX timestamp for the real stop time (stop time + extra stop time configured for recordings)
| duration | the duration in seconds
| channel | the channel id
| channel_icon | the channel icon
| channelname | the name of the channel
| title | titles in different languages
| disp_title | standard title
| subtitle | subtitles in different languages
| disp_subtitle | standard subtitle
| description | descriptions in different languages
| disp_description | standard description
| pri | I think this should be the priority
| retention | 
| container | 
| config_name | the name of the recording config
| owner | the username of the owner
| creator | the username of the creator
| filename | the filename of the recording on the disk
| errorcode | 
| errors | 
| data_errors | 
| dvb_eid | 
| noresched | 
| autorec | 
| timerec | 
| content_type | 
| broadcast | 
| url | the url for downloading over http
| filesize | size of the file
| status | status of the recording
| sched_status | 
| duplicate | 