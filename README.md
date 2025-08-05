# Diffusion_Based_Generative_Age_Estimation_with_Conformal_Prediction

In this project, we programmed and tested two separate systems: one based on
conformal prediction for age estimation, and the other on a diffusion model for generating
synthetic faces. First, we fine-tuned a diffusion model on the UTKFace dataset so it
could generate realistic face images from simple text prompts describing age, gender,
and ethnicity (for example, “a 50-year-old Asian male”). Next, we used these prompts
to generate a variety of fake face images. We then took these images and ran them
through our age estimation model, which uses conformal prediction to output a 90
percent confidence interval for the predicted age.
Our main goal was to see if the age estimation system, when faced with completely
synthetic images, still produces intervals that include the true ages we specified in
the prompts. This setup let us check how well the model’s confidence intervals match
reality when working with machine-generated data. All programming, data processing,
and analysis were done in Python using PyTorch, TensorFlow, and other open-source
tools, making our process transparent and reproducible
