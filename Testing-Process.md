## Registration (with iterations):
- Full positive scenario
- Go to registration page
- Fill in username (>20 characters)
- Fill in the email address (like user@domain.com)
- Click on the avatar selection field, select a picture for the avatar from picture formats. jp(e)g, png, jfif.
- In the tag clouds that appear, select any 2 tags and the category "Do It Yourself" (exactly it, because it is the latest). Of any two, you can choose "Memes" and "Space"
- Save QR code. 
- Save Text Private Key 
- From the bottom, press the blue button "I saved my key" (does not appear immediately)
> EXPECTED RESULT: The main page opens with the three categories selected. There will be a couple of hundredths of PKoins on the account for transactions.

## Create an empty post
- News feed, post creation (top of the feed)
- Click "publish" with empty fields.
> EXPECTED RESULT: message about blank fields

## Create a post with tags
- >5 tags per post
- News feed, post creation (top of the feed)
- In the "category/tags" field, select five tags and try to select the sixth
> EXPECTED RESULT: Message that the maximum tags are five

- Categories with total number of tags inside >5
- News feed, post creation (top of the feed)
- Write random text in the body of the post
- In tags, select specially created categories. Mark with three tags and with four
> EXPECTED RESULT: Message that maximum tags is five, plus add tags up to five. Should be "3, 4, 5, test, 6"

## Create a post with links (with iterations)
- Adding a link
- News feed, post creation (top of the feed)
- First button (add link to website or video)
- Tag: test
- Body: >=30 characters
- In the dialog, type in (for example) 123 - Google Search. Publish.
> EXPECTED RESULT: following a link in a new window

## Create a post with pictures
- Adding Images (with Variations)
- News feed, post creation (top of the feed)
- The second button, "Attach image", click
- Select one image file, after, add 9 more files along the same path
- Tag: test
- Body: >=1 character. Publish
> EXPECTED RESULT: Attach one file, then attach the other 9, then publish them.

## Create a post with a byte limit
- Unsuccessful byte ceiling post (with options)
- News feed, post creation (top of the feed)
- Enter >maximum characters/bytes (it is in Lorem Ipsum.txt file)
- Enter any tag (test)
- Publish
> EXPECTED RESULT: Request to arrange the text into several posts

## Nickname change
- Go to login page
- Enter key, log in
- Go to account settings, edit profile
- In the column "nickname" enter another nickname. Save Changes

## Video viewing
- Go to authorization link
- Enter authorization key, login
- In the news feed, go to the "Video" tab, to the left of the feed
- Click on the first video
- If the video plays and the pause button appears, success.

## Authorization
- Entrance by QR.
- Follow the link
- Click on the "upload qr-code" button, to the right of the "password" input field
- Select a test QR code
> EXPECTED RESULT: enters under the specified data. Shows the news feed. Must be logged in as user Redhead_Sorceress.