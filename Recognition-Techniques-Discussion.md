For details on the results of the recognitions, see [Recognition Results Explanation](https://github.com/benfmiller/audalign/wiki/Recognition-Results-Explanation).

There are four different types of recognitions implemented. [Recognize](#Recognize) uses the fingerprinting technique. [Correcognize](#Correcognize) uses cross-correlation with the audio arrays. [Correcognize_spectrogram](#Correcognize_spectrogram) uses cross-correlation with the audio spectrograms. [Visrecognize](#Visrecognize) uses either ssim or mse with the audio spectrograms.

## Recognize

Recognize is the primary functionality of audalign, though it isn't perfect for all applications, which is where the other methods shine. It is the most robust out of all the techniques.

Each file must be fingerprinted first, then recognize uses the fingerprints.

A spectrogram is first calculated from the audio files, then peaks are calculated from the spectrogram. A hash is then calculated from the peaks. The structure of the hash is defined by audalign's hash_style property. The four hash_styles are as follows:

- *base* hash style consists of two peaks. Two frequencies and a time difference. Creates many matches but is sensitive to noise.
- *panako* hash style consists of three peaks. Two differences in frequency, two frequency bands, one time difference ratio. Creates few matches, very resistant to noise.
- *panako_mod* hash style consists of three peaks. Two differences in frequency and one time difference ratio. Creates less matches than base, more than panako. moderately resistant to noise
- *base_three* hash style consists of three peaks. Three frequencies and two time differences.

Panako hash was the idea of [github.com/JorenSix/Panako](https://github.com/JorenSix/Panako)

Recognize then uses the fingerprints and finds exact matches between files.

### Pros

- insensitive to noise
- parameters can be adjusted for better accuracy and more fingerprints
- preset parameters with audalign.set_accuracy()
- different hashes have slightly different results
- uses audio "features"
- Fairly fast

### Cons

- Higher accuracy is memory intensive
- Requires sound events longer than 1/4 seconds ( bad with bursts )
- Harder to tweak parameters

To tweak specific parameters, values in fingerprint.py should be adjusted

## Correcognize

### Pros

### Cons

## Correcognize_spectrogram

### Pros

### Cons

## Visrecognize

### Pros

### Cons
