# Water Pollution Detection System

An AI-powered web application to detect water pollution from images using a Convolutional Neural Network (CNN). Users can upload a water image or provide an image URL, and the app predicts whether the water is Clean or Polluted.

---

## 🌍 Problem Statement

Water pollution is a major environmental issue affecting human health and ecosystems. Manual monitoring is time-consuming and expensive.

This project automates water quality detection using image analysis and deep learning.

---

## 🧠 Model Architecture & Performance

Type: CNN using TensorFlow/Keras

Input Size: 224x224 RGB images

Output Classes: Clean / Polluted

Training Metrics: (Add your training/validation accuracy and loss here)

---

## 🖥 Web Application

Built with: Streamlit

**Features:**

* Upload a local image or provide an image URL
* Automatic prediction with confidence score
* Clean water shows balloons; Polluted water shows a warning
* Image and prediction displayed side by side

---

## 📥 Model Download

The pre-trained model is hosted on Google Drive. You can download it directly using this link:

[Download water_pollution_cnn.h5](https://drive.google.com/uc?export=download&id=1Wd5tt-whVJTHIAnwMRmro9XG1zFmtqHj)

Or use the following Python snippet to download it automatically:

<pre class="overflow-visible!" data-start="1585" data-end="2125"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>import</span><span> gdown
</span><span>import</span><span> os
</span><span>from</span><span> tensorflow.keras.models </span><span>import</span><span> load_model

</span><span># File ID from Google Drive</span><span>
file_id = </span><span>"1Wd5tt-whVJTHIAnwMRmro9XG1zFmtqHj"</span><span>
url = </span><span>f"https://drive.google.com/uc?export=download&id={file_id}</span><span>"
output = </span><span>"water_pollution_cnn.h5"</span><span>

</span><span># Download the model if it doesn't exist</span><span>
</span><span>if</span><span></span><span>not</span><span> os.path.exists(output):
    </span><span>print</span><span>(</span><span>"Downloading model..."</span><span>)
    gdown.download(url, output, quiet=</span><span>False</span><span>)
</span><span>else</span><span>:
    </span><span>print</span><span>(</span><span>"Model already exists locally."</span><span>)

</span><span># Load the model</span><span>
model = load_model(output)
</span><span>print</span><span>(</span><span>"Model loaded successfully!"</span><span>)
</span></span></code></div></div></pre>

> This keeps your GitHub repo under 100 MB while allowing users to access the full model automatically.

---

## 💻 Run Locally

<pre class="overflow-visible!" data-start="2256" data-end="2427"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git </span><span>clone</span><span> https://github.com/Rajasree-25/water_pollution_detection.git
</span><span>cd</span><span> water_pollution_detection/app
pip install -r ../requirements.txt
streamlit run app.py
</span></span></code></div></div></pre>

---

## 🌐 Live Deployment

Access the live demo here:

[Streamlit App](https://share.streamlit.io/Rajasree-25/StreamClean/master/app/app.py)

---

## 🖼 Usage Example

<pre class="overflow-visible!" data-start="2616" data-end="3196"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span>from</span><span> tensorflow.keras.preprocessing </span><span>import</span><span> image
</span><span>import</span><span> numpy </span><span>as</span><span> np
</span><span>from</span><span> tensorflow.keras.models </span><span>import</span><span> load_model

</span><span># Ensure the model is downloaded first</span><span>
model = load_model(</span><span>"water_pollution_cnn.h5"</span><span>)

</span><span># Load an image to predict</span><span>
img_path = </span><span>"sample_water.jpg"</span><span></span><span># Replace with your image path</span><span>
img = image.load_img(img_path, target_size=(</span><span>224</span><span>, </span><span>224</span><span>))
x = image.img_to_array(img)
x = np.expand_dims(x, axis=</span><span>0</span><span>) / </span><span>255.0</span><span>

</span><span># Predict</span><span>
pred = model.predict(x)
classes = [</span><span>"Clean"</span><span>, </span><span>"Polluted"</span><span>]
</span><span>print</span><span>(</span><span>f"Prediction: {classes[np.argmax(pred)]}</span><span> with confidence </span><span>{np.max</span><span>(pred)*</span><span>100</span><span>:</span><span>.2</span><span>f}%")
</span></span></code></div></div></pre>

---

## 🔮 Future Improvements

* Add more water quality categories
* Real-time video monitoring
* Mobile app integration

---

## 👨‍💻 Developer

Developed by: **Rajasree**

Built using TensorFlow & Streamlit
