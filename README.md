Task 05 – Neural Style Transfer

Overview
This project applies the artistic style of one image to the content of another image using Neural Style Transfer (NST).

The implementation is written in Python and runs in Google Colab. It uses a VGG19 model pre-trained on ImageNet to extract content and style features, then optimizes a generated image to combine them.

Technologies Used:
- Python
- PyTorch
- Torchvision
- Pillow (PIL)
- Matplotlib
- Google Colab
  
How It Works
1. Load a content image (the image whose objects and structure should be preserved).
2. Load a style image (the image whose artistic appearance should be applied).
3. Use pre-trained VGG19 layers to extract content and style features.
4. Calculate content loss and style loss using feature maps and Gram matrices.
5. Optimize the generated image using the Adam optimizer.
6. Save the final stylized image as neural_style_transfer_output.png.

How to Run
1. Open the notebook Task_05_Neural_Style_Transfer.ipynb in Google Colab.
2. Select Runtime → Change runtime type → T4 GPU (recommended; CPU can be slower).
3. Run the notebook cells in order.
4. When prompted, upload two images:
   - A content image with content in its filename, for example content.jpg.
   - A style image with style in its filename, for example style.jpg.
5. Wait for the optimization to finish.
6. The output image will be displayed, saved as neural_style_transfer_output.png, and downloaded by the notebook.
