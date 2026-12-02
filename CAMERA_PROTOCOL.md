# Camera API contract
GET /status -> JSON camera ready state
GET /capture -> image/jpeg single frame
GET http://192.168.4.1:81/stream -> MJPEG
POST /display -> JSON {"status":"SUCCESS|NOT_REGISTERED|ALREADY_PRESENT","name":"...","roll":"..."}

Firmware must implement CORS OPTIONS/preflight and Access-Control-Allow-Origin/Methods/Headers for Android WebView. Use stable 5V supply. Do not connect two 5V sources together.
