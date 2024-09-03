Welcome to the MirrorWeb wiki!
### In the festive moments of the **#100daysofmiva** Challenge I give to you...🥁🥁🥁...

# 🕵️‍♂️ MirrorWeb: The Ultimate Web Cloning Adventure!
Welcome to MirrorWeb, where the web is not just a place of endless scrolling but a realm where you can clone, capture, and play around with web pages like never before! 🚀

## 🌟 What's MirrorWeb All About?
MirrorWeb is your go-to tool for downloading web pages and all their related assets—HTML, CSS, and JavaScript—so you can view them locally in your browser. Think of it as your personal web-scraping assistant but with a flair for the dramatic. Whether you’re looking to archive your favorite web pages or just experiment with web design, MirrorWeb has got you covered!

## 🧩 Features:
* Web Page Cloning: Download and save web pages, including HTML, CSS, and JavaScript.
* Local Viewing: Load the saved web pages in your browser with just a click.
* Dynamic Rendering: Use Flask to dynamically serve your pages and manage assets.
## 🚀 How to Get Started:
1. Clone the Repository:
```
git clone https://github.com/yourusername/MirrorWeb.git
cd MirrorWeb
```
2. Set Up Your Virtual Environment:
```
python -m venv myvenv
source myvenv/bin/activate  # On Windows, use `myvenv\Scripts\activate`
```
3. **Install Dependencies:**
```
pip install -r requirements.txt
```
4. **Run the Flask App:**
```
python app.py
```
5. **Access the App:** Open your browser and go to _http://127.0.0.1:5000_. Click the "Load Page" button and let the magic happen! ✨

## 🎨 GitHub Pages Setup:
To ensure your GitHub Pages is as cool as it can be, make sure your index.html, style.css, and some_script.js are in the root directory of your GitHub Pages branch (usually main or gh-pages). Here’s how:

1. **Move Files to Root:**
```
git mv templates/index.html .
git mv templates/style.css .
git mv templates/some_script.js .
```
2. **Commit and Push Changes:**
```
git add .
git commit -m "Move files to root for GitHub Pages"
git push origin main
```
3. **Check GitHub Pages**: Visit https://yourusername.github.io/MirrorWeb/ to see your deployed site. 🕶️

## 🌐 Deploy to Heroku:
1. **Create a Procfile:** Add this line to a file named Procfile in your project root:
```
web: python app.py
```
2. **Deploy:**
* Log in to Heroku
```
heroku login
```
* Create a new Heroku app:
```
heroku create
```
* Deploy your code:
```
git push heroku main

```
* Open your app in the browser
```
heroku open
```

***


## 🚧 A Note on the Journey:
Developing MirrorWeb has been quite the adventure. From navigating the tangled web of GitHub Pages requirements to ensuring Flask serves files from unexpected directories, it’s been a rollercoaster of fun and frustration. 😅 Each step was a challenge, but hey, that’s what makes this journey memorable!

So, if you encounter any quirks or challenges, just know you’re in good company. Whether it’s debugging an error or figuring out why your page isn’t showing up, remember: It’s all part of the fun!

## 🏆 Contributions & Feedback:
Feel free to contribute to this project, report issues, or just drop a message to say hi. Your feedback and support mean the world! 🌍

Happy cloning and keep on coding! 🎉

***
