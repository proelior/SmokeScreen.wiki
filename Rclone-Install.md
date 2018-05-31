# Bring Ubuntu up to date
`$ sudo apt update && sudo apt upgrade && sudo apt dist-upgrade`

## Remove any previous rclone installs (config files are preserved)
`$ sudo rm /usr/bin/rclone`

## Install curl
`$ sudo apt install curl -y`

## Download latest rclone version
`$ curl -O https://downloads.rclone.org/rclone-current-linux-amd64.zip`

## Extract it
`$ unzip rclone-current-linux-amd64.zip`

## Copy rclone to /usr/bin and adjust permissions
`$ cd rclone-*-linux-amd64`

`$ sudo cp rclone /usr/bin/`

`$ sudo chown root:root /usr/bin/rclone`

`$ sudo chmod 755 /usr/bin/rclone`

## Update mandb
`$ sudo mkdir -p /usr/local/share/man/man1`

`$ sudo cp rclone.1 /usr/local/share/man/man1/`

`$ sudo mandb`

## Clean leftover files
`$ cd ~`

`$ rm -Rf rclone-v*`

`$ rm rclone-current-linux-amd64.zip`


## Run rclone config to setup. See rclone config docs for more details.

rclone config

Add a "remote" (n)
No remotes found - make a new one
n) New remote
r) Rename remote
c) Copy remote
s) Set configuration password
q) Quit config
n/r/c/s/q> n
What I call, overflowing with creativity … gd
name> GSUITE
Select Cloud Google Drive (11)
Choose a number from below, or type in your own value
11 / Google Drive
   \ "drive"
Storage> 11
Paste id and secret from  https://console.developers.google.com/
Google Application Client Id - leave blank normally. 
client_id> xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.apps.googleusercontent.com
client_secret> xxxxxxxxxxxxxxxxxxxxxxxx
Scope that rclone should use when requesting access from drive.
Choose a number from below, or type in your own value
1 / Full access all files, excluding Application Data Folder.
   \ "drive"
scope> 1

ID of the root folder - leave blank normally.  Fill in to access "Computers" folders. (see docs).
root_folder_id> LEAVE BLANK (just press enter)

Service Account Credentials JSON file path  - leave blank normally.
Needed only if you want use SA instead of interactive login.
service_account_file>  LEAVE BLANK (just press enter)
And finally allow automatic configuration (y)
Remote config
Use auto config?
 * Say Y if not sure 
 * Say N if you are working on a remote or headless machine or Y didn't work
y) Yes
n) No
y/n> n
Verify your google account and paste the code returned
Configure this as a team drive?
y) Yes
n) No
y/n>  n
Then Y for ‘yes this is ok’ and you have your remote!
Install rclone cache

However, Rclone has an exciting new feature (currently still in beta) to cache your data. If you're interested, read on. First of course you need to update Rclone to the latest beta (part 6 of this tutorial offers an easy upgrade script).

Type n to add a New remote.

You are asked to give a name. For this tutorial to work properly, please make sure you type:
GSUITE-CACHE

Now pick option 6 - Cache a remote "cache" (make sure you check if it is still option 6, because Rclone does shift around numbers with each new version).

When asked for remote to cache, type
GSUITE:

Leave URL to Plex server empty as well, just Enter.

In the next field, type your Plex username or email address.

Type y that you want to store your Plex password (if you wish). Then enter your password for Plex twice.

You can enter through the following options (that will pick the default values):

Chunk size: Enter to select the default 5MB.
Cache time: Enter to select the default 6 hours.
Maximum chunk size: Enter to select the default 10GB.

Type y that Yes, all is okay and then q to Quit config.

You should see both drives in your list of current remotes:``