Recognitions or Matches are the core operation for aligning. Each alignment is made up of separate alignments between each file which are combined and processed to form an alignment

There are four different types of recognitions implemented. Recognize uses the fingerprinting technique. Correcognize uses cross-correlation with the audio arrays. Correcognize_spectrogram uses cross-correlation with the audio spectrograms. Visrecognize uses either ssim or mse with the audio spectrograms.

The target file is the first file passed into the recognition functions. It is also the only file directly passed into the recognition_directory functions. All other files are against files.

## Every Recogition

- match_time
- match_info

match_time contains the time in seconds it took to do the recognition. This stage of recognize is very fast if the target file has been

match_info contains all actual alignment information. Each key in match_info is an filename that was recognized against. This is the second file name given for all recognitions other than recognize. If it is a recognition directory, the keys are every file in the given directory that is not the target file and resulted in a positive match.

```
{
    "match_time": (float),
    "match_info": {
        against_filename : {
            ...
        }
    }
}
```

Every against_filename dictionary has the key "offset_seconds".

## Recognize

## Correcognize

## Correcognize_spectrogram

## Visrecognize
