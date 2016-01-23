# WArning: subject to change soon

### Install Rapuma
1. Navigate to the "deploy" folder found in the SIL-B [repo](https://github.com/sil-student-projects/web-scriptureforge). Which will look something like ``` cd ~/src/web-scriptureforge/deploy ```
2. Deploy using ansible


   ```ansible-playbook -i hosts rapuma_install.yml --limit localhost -K```

### Setup Rapuma
1. Setup a user name

   ```rapuma system setup name -s "<Your Name>"```
2. Set your user ID

   ```rapuma system setup uid -s <user_id>```
3. Set Rapuma's publishing folder 
> This is where project settings and components for you rapuma projects will be stored. For the typesetting project I have setup a publishing in the web-scriptureforge directory at ```cd /web-scriptureforge/Publishing
Quote break.

   ```rapuma system setup projects -s "<path to your directory"```
> For my purposes I used ```rapuma system setup projects -s "~/src/web-scriptureforge/Publishing"
Quote break.

### Setup rapuma project
1. In your publishing folder create a folder for the project.

   ``` mkdir <myproject> ```
2. Create a component directory and a folder for your usfm file.
   ``` mkdir -p <myproject>/Component/<groupname>

3. Copy your usfm file in to the directory you just created
4. Setup the project with rapuma
   
   
   ```rapuma group <groupname> GOSPEL group add --component_type usfm --cid_list mat -s "<myproject>/Component/<groupname>/"```
