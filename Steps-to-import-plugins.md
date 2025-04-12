When you're on your custom-designed UI webpage and want to add one of the listed AI features while integrating it with existing functionalities, you can do so by importing the appropriate plugins. You can integrate one or more AI features into a single UI.

* [Text: Keyword Prediction](https://github.com/UNC-Project-Open-AAC/OS-DPI/blob/ai-plugin/src/thinking/websocket/ai-plugin/isolate-ui/isolate-text-keyword.osdpi.zip)
* [Text: Utterance Prediction](https://github.com/UNC-Project-Open-AAC/OS-DPI/blob/ai-plugin/src/thinking/websocket/ai-plugin/isolate-ui/isolate-text-utterance.osdpi.zip)
* [Image: Keyword Prediction](https://github.com/UNC-Project-Open-AAC/OS-DPI/blob/ai-plugin/src/thinking/websocket/ai-plugin/isolate-ui/isolate-image-keyword.osdpi.zip)
* [Image: Utterance Prediction](https://github.com/UNC-Project-Open-AAC/OS-DPI/blob/ai-plugin/src/thinking/websocket/ai-plugin/isolate-ui/isolate-image-utterance.osdpi.zip)

### Step 1. Download the AI-plugin feature
<img width="1415" alt="download-zip" src="https://github.com/user-attachments/assets/eec3caed-7cfb-460f-b58b-6eb125a040d5" />

### Step 2. Unzip the downloaded .zip file and get .osdpi file
<img width="1415" alt="unzip" src="https://github.com/user-attachments/assets/85709560-aae8-40f6-b008-35a8e95b6ac0" />
<img width="1415" alt="osdpi" src="https://github.com/user-attachments/assets/5bf22333-982e-4d20-bb09-a1ae095a11fb" />

### Step 3. Go to the current UI you're working on, and click `Load Plugin`
<img width="1415" alt="load-plugin" src="https://github.com/user-attachments/assets/d633e0ac-8568-4e16-b3ed-ffe90a003545" />

### Step 4. Click on the .osdpi AI-plugin file
<img width="1415" alt="loading" src="https://github.com/user-attachments/assets/b61daf5b-c375-43a5-bcfb-5d6479ecdbe4" />
<img width="1415" alt="loaded" src="https://github.com/user-attachments/assets/9221e589-f37a-4316-b70a-595b809679ff" />

### Step 5. (Optional) Remove unnecessary display window
<img width="1415" alt="rm-display" src="https://github.com/user-attachments/assets/99de5be0-f030-4d5c-a4f7-59133685e6a9" />

### Step 6. (Optional) Adjust the size of stacks and grids
<img width="1415" alt="adjust-scale" src="https://github.com/user-attachments/assets/00ff172a-84d7-489a-8f43-346fab9fbf86" />
<img width="1415" alt="complete" src="https://github.com/user-attachments/assets/8d87a606-87c6-4085-a11b-775fa332cd0f" />

### Step 7. (Optional) Remove redundant backend sockets/keyboards
If multiple AI plugins are integrated, ensure that redundant backend sockets/keyboards are removed, maintaining only a single active connection. The original design ensures that each integration has one connection. Therefore, when multiple integrations are used, the redundant connections must be removed. Since all backend socket/keyboard pairs are identical, removing any one of them is sufficient.
<img width="1415" alt="redundant" src="https://github.com/user-attachments/assets/7f41ab3a-3361-4577-b98a-c2a024fa846d" />
<img width="1415" alt="clear" src="https://github.com/user-attachments/assets/6770d38f-9f0d-4992-b0c8-c028797ca585" />

### Step 8. Enter a keyword or an image to interact with the plugins!
* If you want to know how to interact with the AI-plugin features, please see the wiki page [How to interact with the plugins](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/How-to-interact-with-the-plugins).
