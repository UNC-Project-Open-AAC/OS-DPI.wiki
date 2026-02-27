The backend is currently deployed temporarily on the UNC [MURGe-Lab](https://murgelab.cs.unc.edu/) server.  
All four AI plugin features use the same URL: https://be12-152-2-133-84.ngrok-free.app.  
If future developers wish to replace the backend with their own models, they should update the URL used in the socket connection.  
For a local setup, the URL should be in the following format: [ws://localhost:4560/](ws://localhost:4560/).   
You can find the backend scripts at this repository: [ai-plugin](https://github.com/UNC-Project-Open-AAC/OS-DPI/tree/ai-plugin/src/thinking/websocket/ai-plugin)


***

**The backend socket should be automatically integrated when loading the AI plugin. However, if the integration fails or you prefer to set it up manually, here is the instructions:**

### Step 1. Click on the `Methods` tab and add a new `Method`
<img width="1415" alt="new-method" src="https://github.com/user-attachments/assets/203e8f12-1d5a-48a0-ac19-44df6d474b9a" />

### Step 2. In the `New method`, add a `Socket Handler`
<img width="1415" alt="socket-handler" src="https://github.com/user-attachments/assets/067bcdaa-fd10-4106-be8b-1174220caaca" />
<img width="1415" alt="add-socket-handler" src="https://github.com/user-attachments/assets/70d9723f-d088-46fa-9edd-f7c7fafbb343" />

### Step 3. Modify the settings of the Socket Handler
* Name: socket
* Active: ✅
* State Name:$socket
* URL: https://be12-152-2-133-84.ngrok-free.app
* Responses: emit
* (Optional) Filters: Field - #sheetName, Operator - equals, Value - 'prompts'; If want to know what `Filters` do, please see the wiki page [How to customize the prompt](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/How-to-customize-the-prompt).
<img width="1415" alt="add-filter-response" src="https://github.com/user-attachments/assets/2fb79fc2-2f09-4e9c-b6b7-d397b2e3c784" />
<img width="1415" alt="complete-socket" src="https://github.com/user-attachments/assets/2757385b-455d-4a1e-94c1-b9c59196d307" />

### Step 4. Enter a keyword or an image to interact with the backend!
* If you want to know how to interact with the AI-plugin features, please see the wiki page [How to interact with the plugins](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/How-to-interact-with-the-plugins).
