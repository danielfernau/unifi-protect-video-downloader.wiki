`v1.x documentation`

1. Check if all required parameters are set
2. Check if local target directory exists
3. POST to **/api/auth** with _username_ and _password_ to retrieve API Bearer Token
4. POST to **/api/auth/access-key** with _Bearer Token Authorization header_ to retrieve API Access Key
5. GET from **/api/bootstrap** with _Bearer Token Authorization header_ to retrieve camera list

Then  

**Download video files**  
1. Split the given time range into one-hour segments to prevent too large files  
2. GET video segments from **/api/video/export** using _accessKey_, _camera_, _start_, _end_ parameters  

or  

**Download camera snapshot**  
1. GET snapshot(s) from **/api/cameras/{camera_id}/snapshot** using the _accessKey_  