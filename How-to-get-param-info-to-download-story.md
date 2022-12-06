Normal command to download story:
TTV.exe {user_id} {token} {story_id} {story_name}

## Precondition:
- You need to have a browser (Chrome recommended).
- You need to know how to capture browser requests using Fiddler.
* Installation: https://docs.telerik.com/fiddler/Configure-Fiddler/Tasks/InstallFiddler
* Configure browser: https://docs.telerik.com/fiddler/Configure-Fiddler/Tasks/ConfigureBrowsers
* Configure Fiddler to Decrypt HTTPS Traffic. https://docs.telerik.com/fiddler/Configure-Fiddler/Tasks/DecryptHTTPS
* Trust Fiddler: https://docs.telerik.com/fiddler/Configure-Fiddler/Tasks/TrustFiddlerRootCert

## Get user_id and token:
- Open your browser, go to https://truyen.tangthuvien.vn/.
- Open Fiddler.
- Click Tài khoản then Enter your credentials and click Đăng nhập.
- View request list on Fiddler, find postLogin request.
- Double click on the request to view response.
- Click on JSON to see formatted data.
- In result window, you will find id and remember_token which is user_id and token we need.

## Get story id
- Fiddler is still open.
- Switch to browser with the tab you just login.
- Go to the story you want to download.
- Switch to Fiddler, find _story/comments?story_id=_ request.
- The number on the right of the request is the story_id we need.

## Story name
The last parameter is the file name when all the content is downloaded.
If you want to use the story name from TTV, please set it to "no".
If you need to save with a custom file name, please input it without space.

## Convert to EPUB
- The output html file will be saved into the same folder as TTV.exe
- Use online service: https://convertio.co/html-epub/ to convert from html to epub.
- Use calibre to edit epub meta data