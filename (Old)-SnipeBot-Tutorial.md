# How to make your own Snipe bot

## 1. Fork Snipe from my Github profile <br>
![fork](https://user-images.githubusercontent.com/88643636/162170642-82322ebb-74b8-4d14-8c80-54e6514f614c.png)

## 2. Go to [Replit](https://replit.com/~) and create an account<br>
![Screenshot (8)](https://user-images.githubusercontent.com/88643636/162171070-f6e7253e-4865-4ae8-8146-c45aa5f86d9e.png)

## 3. Create a new Repls by clicking on plus icon<br>
![Screenshot 2022-04-07 174501](https://user-images.githubusercontent.com/88643636/162171469-66465b5a-9d54-4a2e-8d1b-6b1c454bf42a.png)

## 4. Select **Import from Github**<br>
![Screenshot 2022-04-07 174706](https://user-images.githubusercontent.com/88643636/162171969-aa8ae1b6-51ac-4673-bd6f-191110a3136f.png)

## 5. Then choose **SnipeBot** the one that you fork earlier<br>
![Screenshot (9)](https://user-images.githubusercontent.com/88643636/162172629-6929ec92-446d-4fc5-a101-699e9bfe9f87.png)

## 6. After that select *Node.js* as language and *npm start* at the bottom then click *done*<br>
![node](https://user-images.githubusercontent.com/88643636/162182205-8416c21c-ef8b-4b04-9867-a6c1e7cc350a.png)

## 7. Add your bot token by clicking the lock icon:
### key = token
### value = your bot token here
## Then click *Add new secret*<br>
![token](https://user-images.githubusercontent.com/88643636/162191666-955a8b9c-6ff9-422d-9f37-a9cceb4cfeed.png)


## 7. Navigate to *shell* and copy paste this:<br> 
### npm init -y && npm i --save-dev node@16 && npm config set prefix=$(pwd)/node_modules/node && export PATH=$(pwd)/node_modules/node/bin:$PATH <br> 
## then click Enter
![Screenshot 2022-04-07 182406](https://user-images.githubusercontent.com/88643636/162182839-a5441784-9ac2-404e-b9b1-415b65aafe6e.png)

## 8. After finishing the previous step go to *package.json* and add the following line under the "scripts":<br>
### "start: node.",<br>
## Don't forget the comma at the end!<br>

![package](https://user-images.githubusercontent.com/88643636/162183669-25447078-83e3-490d-bbf4-47258c7c3663.png)<br>
![start](https://user-images.githubusercontent.com/88643636/162183694-f4995463-727d-4fef-a32c-f1d12a459361.png)

## 9. Then press the *Run* button, wait for the installation and it should work<br>
![ok](https://user-images.githubusercontent.com/88643636/162187246-f9f5b7f2-b328-47ee-a0e8-5de0e019541d.png)

## 10. Of course it's not done yet we need to host our bot in order to work 24/7, to host your bot go to [Uptime Robot](https://uptimerobot.com/) and create an account<br>
![robot](https://user-images.githubusercontent.com/88643636/162185848-ace65447-00f4-4d83-adcf-30cc71f1ed15.png)

## 11. After creating an account click on *Add new monitor*<br>
![add](https://user-images.githubusercontent.com/88643636/162186169-164b0a7a-8a9f-43a8-9e45-d600a41a786a.png)

## 12. Go back to [Replit](https://replit.com/~) and copy your bot url<br>
![url](https://user-images.githubusercontent.com/88643636/162187873-ae9ec913-1115-41f3-bcbc-39a04f156bb0.png)

## 13. Back to [Uptime Robot](https://uptimerobot.com/) and fill in the requirements
### Monitor: HTTPS
### Name: Your botname here
### Url(or IP): Paste the url you copy from Replit
## and then click *Create Monitor* and it's done.
![fillup](https://user-images.githubusercontent.com/88643636/162188540-70d015c6-0134-4732-9641-b2dc230dc73c.png)

