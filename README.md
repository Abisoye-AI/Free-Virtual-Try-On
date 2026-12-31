# Free-Virtual-Try-On
Upload a photo of yourself and a photo of a piece of clothing, and get back a picture of you wearing it. It runs in one notebook on Google Colab's free GPU, with no API key, no payment and no training.

What this project is

The try on model is FASHN VTON 1.5, which was built and trained by FASHN AI. I did not train it. This project is the application around it: photo cleaning, safety checks, error handling, sharpening, a studio background, accounts and a website.

Features
Works with tops, trousers and skirts, and dresses or full outfits
Detects whether the clothing photo shows a person wearing it or only the item
Removes the background from flat or hanging clothing photos
Doubles the output resolution and adds a clean studio background (both optional)
Offers three quality levels: Fast (20 steps), Balanced (30) and Best (50)
Checks both uploads and the result with a nudity filter
Opens as a website, with an optional temporary public link
Has optional accounts with a saved wardrobe and past results
Quick start
Click the Open in Colab badge above.
Choose Runtime → Change runtime type → T4 GPU → Save.
Choose Runtime → Run all. The first run downloads about 3 GB, so allow several minutes.
Scroll to the bottom and use the website there, or open the gradio.live link on your phone.

Design decisions

Number format on the T4. The T4 has no native bfloat16 support, but PyTorch can still select it through slow emulation. The notebook detects this and uses float16 instead. If the model produces invalid numbers, it switches to float32 and tries again.

Pose detection on the CPU. This costs a few seconds but avoids CUDA version conflicts with ONNX Runtime.

Light clothing. White items are placed on a light grey background instead of white so their edges stay visible to the model.

Fallbacks. If a background cutout looks unreliable, the original image is used.

One picture at a time. A lock and a queue stop several users from exhausting GPU memory.

Models and credits
Component	Used for	Licence
FASHN VTON 1.5	Generating the try on image	Apache 2.0
FASHN Human Parser	Finding body and clothing regions	See its licence section; commercial use is restricted
DWPose and YOLOX	Finding the person and pose	Apache 2.0
IS-Net (DIS), via rembg	Removing backgrounds	Apache 2.0 (DIS), MIT (rembg)
Real-ESRGAN	Sharpening	BSD 3 Clause
Falconsai NSFW detection	Nudity filter	Apache 2.0
Spandrel	Loading the sharpening model	MIT
Tips for good results
Face the camera in good light with your arms away from your body.
Lay the clothing flat or hang it so all of it is visible.
If the result looks wrong, change the variation number or choose Best.

Limitations
This is a visual preview. It does not measure size or predict real fit.
Hands, logos, text and fine patterns may not come out accurately.
Parts of the original clothing can remain, especially if it is loose.
The nudity filter can make mistakes in both directions.
The website only works while the notebook is running. Free Colab sessions last up to 12 hours and can end sooner.
Google does not allow free Colab sessions to be used mainly through a web page. Treat this as a demo, not as hosting.


Privacy and responsible use
Only use photos of adults who have given permission. Do not use results to mislead or embarrass anyone.
Photos are processed on the machine running the notebook. With the public link on, they also travel through Gradio's sharing service.
When a user is logged in, results are saved automatically. Saved pictures are not encrypted, so whoever runs the notebook can open them.
Passwords are stored as salted scrypt hashes, but the account system is meant for demos and has not had a security review. Do not reuse an important password.
