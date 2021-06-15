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

### Cons

- More sensitive to noise than fingerprinting
- Less accurate time-wise than correlation ( within roughly 0.04 seconds )
- locality takes longer the smaller the locality window

## Visrecognize

# Not done here down!!

visrecognize operates on the spectrograms of the audio files. It has the same accuracy time-wise as fingerprinting. Correlation_spectrogram also always returns a result, even if there isn't enough confidence to guarantee it. This method is more feature based and better able to pull a feature out of the signal than regular correlation, but faces the same problems with spectrograms as fingerprinting.

All values passed into kwargs are sent to scipy.signal.find_peaks.

Reducing the sample rate mainly gets rid of higher frequency noise, which can be beneficial, and it doesn't affect speed much if at all. The default sample rate is the same throughout audalign and can be found in fingerprint.py, which is 44100.

The scaling factor is calculated by: max(correlation) / len(correlation) / fingerprint.DEFAULT_WINDOW_SIZE / 100. This normalizes for audio file length and the 100 gives a more understandable range of values.

### Pros

- Better feature extraction than correlation
- very fast without locality
- always returns a result
- not much to configure

### Cons

- More sensitive to noise than fingerprinting
- Less accurate time-wise than correlation ( within roughly 0.04 seconds )
- locality takes longer the smaller the locality window

### Pros

### Cons
