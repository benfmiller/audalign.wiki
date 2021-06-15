For details on the results of the recognitions, see [Recognition Results Explanation](https://github.com/benfmiller/audalign/wiki/Recognition-Results-Explanation).

There are four different types of recognitions implemented. [Recognize](#Recognize) uses the fingerprinting technique. [Correcognize](#Correcognize) uses cross-correlation with the audio arrays. [Correcognize_spectrogram](#Correcognize_spectrogram) uses cross-correlation with the audio spectrograms. [Visrecognize](#Visrecognize) uses either ssim or mse with the audio spectrograms.

All files when read are converted to 1 channel, 16 bit, 44100 hertz, and normalized. This gave the best results in all applications. For correlations, sample rate can be changed with the function parameter.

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
- fairly fast

### Cons

- higher accuracy is memory intensive
- requires sound events longer than 1/4 seconds ( bad with bursts )
- harder to tweak parameters
- less accurate time-wise ( within roughly 0.04 seconds )

To tweak specific parameters, values in fingerprint.py should be adjusted

## Correcognize

Correcognize uses cross-correlation through scipy.signal.correlate, so it is purely amplitude based. It is able to be much more accurate time-wise, though it is much more sensitive to noise. correlation always returns a result, even if there isn't enough confidence to guarantee it. If there is a known alignment and the fingerprinting technique doesn't return any results, there is a good chance this method returns a correct alignment.

All values passed into kwargs are sent to scipy.signal.find_peaks.

Reducing the sample rate can lead to huge speedups with locality without sacrificing accuracy. Reducing the sample rate also gets rid of higher frequency noise, which can be beneficial. The default sample rate is the same throughout audalign and can be found in fingerprint.py, which is 44100.

The scaling factor is calculated by: max(correlation) / len(correlation) / 65536. 65536 is the range of 16 bit audio. This also normalizes for longer audio files

### Pros

- very accurate time-wise ( within roughly 0.001 seconds or better )
- very fast without locality
- always returns a result
- not much to configure
- not memory intensive

### Cons

- sensitive to Noise
- locality takes longer the smaller the locality window

## Correcognize_spectrogram

Correcognize_spectrogram uses cross-correlation through scipy.signal.correlate on the spectrograms of the audio files. It has the same accuracy time-wise as fingerprinting. Correlation_spectrogram also always returns a result, even if there isn't enough confidence to guarantee it. This method is more feature based and better able to pull a feature out of the signal than regular correlation, but faces the same problems with spectrograms as fingerprinting.

All values passed into kwargs are sent to scipy.signal.find_peaks.

Reducing the sample rate mainly gets rid of higher frequency noise, which can be beneficial, and it doesn't affect speed much if at all. The default sample rate is the same throughout audalign and can be found in fingerprint.py, which is 44100.

The scaling factor is calculated by: max(correlation) / len(correlation) / fingerprint.DEFAULT_WINDOW_SIZE / 100. This normalizes for audio file length and the 100 gives a more understandable range of values.

### Pros

- Better feature extraction than correlation
- very fast without locality
- always returns a result
- not much to configure
- not memory intensive

### Cons

- More sensitive to noise than fingerprinting
- Less accurate time-wise than correlation ( within roughly 0.04 seconds )
- locality takes longer the smaller the locality window

## Visrecognize

visrecognize operates on the spectrograms of the audio files. It has the same accuracy time-wise as fingerprinting. It can be difficult to get results as small changes to volume_threshold result in huge differences in computation time. This method is able to pull some features out of audio than fingerprinting, but is very susceptible to noise. It relies on longer audio files to cancel out noise interference as a single noise event might have a great ssim value, but only have one match with that offset.

The spectrograms of the audio files are calculated, then windows with max values greater than volume_threshold are compared. Structural similarity is the main confidence measure; mean squared error can also be calculated, though it is not nearly as good as ssim.

volume floor does an np.clip to bring the lowest values up to the given value.

img_width allows you to compare larger or smaller windows.

Scaling the spectrogram seemed like an exciting course of action, but it ended up only hurting results. I invite you to mess with it. Hopefully it proves more useful to you than it did to me.

In order to get better results with this method than the others, I usually had to adjust the volume_threshold low enough to take around 30 minutes to calculate. The computation time was only sometimes worth it as it seemed to be accurate about 40% of the time. That was on cases where correlation and fingerprinting was unable to get any correct results at all, so it is significantly better.

### Pros

- Can extract features better than other methods
- Not very memory intensive compared to fingerprinting

### Cons

- requires longer audio files
- requires lots of parameter tuning
- Most sensitive to noise
- Less accurate time-wise than correlation ( within roughly 0.04 seconds )
- Good accuracy requires long computations ( minutes up to an hour )
