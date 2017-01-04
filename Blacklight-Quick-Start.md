## Quick Start Guide
## Required Dependencies
1. Node.js (https://nodejs.org/en/download/package-manager/)
2. GIT (https://git-scm.com/downloads)
3. ImageMagick (https://www.imagemagick.org/script/binary-releases.php)
4. Valid credentials and permissions for Gitlab (https://gitlab.entropy.cc/fs-blacklight/fs-blacklight) and FS Stage AEM  instance (https://author13.stage.fourseasons.com)
5. An SSH key configured in your Gitlab account (https://docs.gitlab.com/ce/ssh/README.html)

## Installation Steps ##
#### 1. Install Blacklight Command Line Utility ####
```bash
npm install -g blacklight-cli
```

#### 2. Clone fs-blacklight GIT repo
```bash
git clone git@gitlab.entropy.cc:fs-blacklight/fs-blacklight.git
cd fs-blacklight
npm install
```

#### 3. Setup Config file 
```
cp config/local.json.dist config/local.json
```
Open local.json in your editor of choice, and configure your AEM credentials and ImageMagick executable
```javascript
//...	
"author":{
	"port":4400, // <-- this can be set to any port you want Blacklight to run on
	"sling":{
		"baseUri": "https://author13.stage.fourseasons.com",
		"username": "",
		"password": ""
	}
}
//...
"imageOptimizer":{
	//...
	"imagemagick-convert":"/usr/local/bin/convert" // <-- set to your path. 
}
```
#### 4. Install Core modules ####
```
bl module install fshr.site -u git@gitlab.entropy.cc:fs-blacklight/site.git
bl module install blacklight.edit -u git@gitlab.entropy.cc:blacklight/edit.git
```

#### 5. Install Project modules
```
bl module install fshr.shared
bl module install fshr.magazine
```

#### 6. Start Blacklight and verify pages are working correctly ####
```
bl start
```
In a web browsers navigate to http://localhost:4400/content/fourseasons/en/properties/santafe/destination/things-to-do
The page should look the same as it does here: http://www.stage13.fourseasons.com/santafe/destination/things-to-do/





