There are four different types of recognitions implemented. [Recognize](#Recognize) uses the fingerprinting technique. [Correcognize](#Correcognize) uses cross-correlation with the audio arrays. [Correcognize_spectrogram](#Correcognize_spectrogram) uses cross-correlation with the audio spectrograms. [Visrecognize](#Visrecognize) uses either ssim or mse with the audio spectrograms.

The **target file** is the first file passed into the recognition functions. It is also the only file directly passed into the recognition_directory functions. All other files are against files.
