There are four different types of alignment functions implemented.

- target_align: Uses one target file and aligns against a directory.
- align_files: Aligns each file given against each other file.
- align: Aligns all files in directory against other files in directory.
- fine_align: Takes a recognition from above as input and does a finer alignment with max_lags.

All functions support the parameters for each of the recognizes. If you give parameters that are only used for a different technique, they are ignored. For more details on the parameters for each technique, look at the function docs or [Recognition Results Explanation](https://github.com/benfmiller/audalign/wiki/Recognition-Results-Explanation).

Fine_align cannot be used without one of the other align functions. Max_lags is the maximum offset in seconds, so it narrows the alignment. Correlation is the most accurate time-wise, so it is the default for fine_align. Fingerprinting is usually the best bet for finding the correct alignment, so using both techniques gets the best of both techniques. If you want to use the second best alignment from the regular align funcitons, match_index will reorder them.

**Fingerprints in alignments are independent from previous fingerprints.** If you want to use previous fingerprints in an alignment, save those fingerprints using the *save_fingerprinted_files* method, then give that file name as the *load_fingerprints* option in the alignment.

# Results

Only fine_align has the "fine_match_info" key. The three regular alignments all have the same output. "fine_match_info" is only present in rankings if doing a fine_align.

```
{
    "file_name_a" : int,
    "file_name_b" : int,
    ...,
    "match_info" : {
        "target_file" : {
            "match_time" : int,
            "match_info" : {
                ...
            }
        },
        ...,
    },
    "fine_match_info" : {
        "target_file" : {
            "match_time" : int,
            "match_info" : {
                ...
            }
        },
        ...,
    },
    "names_and_paths" : {
        "file_basename" : "relative path",
        "file_basename" : "relative path",
        ...,
    },
    "rankings" : {
        "fine_match_info" : {
            "target_file" : {
                "against_file" : int,
                ...
            },
            ...
        }
        "match_info" : {
            "target_file" : {
                "against_file" : int,
                ...
            },
            ...
        }
    }
}
```

The "file_name_a", "file_name_b", ... keys are the relative offsets determined by alignment for every file with an alignment found. Those are what is used when writing the files to a destination directory. The offsets are calculated so that the corresonding length of silence just needs to be placed before each file. You can do this manually in a DAW or using the write_destination or the write_shifts_from_results function in audalign.

Each item in "match_info" is a target file key and the recognition against all other files as the value. This is the same result from the corresponding recognition technique. For more info on those results, go to [Recognition Results Explanation](https://github.com/benfmiller/audalign/wiki/Recognition-Results-Explanation).

For fine_align, each item in "fine_match_info" is the target file key and the recognition against all other files as the value with the files pre-shifted by the previous alignment and recognzed within the max_lags.

"names_and_paths" is a dictionary of the file names and their paths, mostly for use in fine_align.

"rankings" is included in each recognition or alignment. Rankings are from 1-10 with 10 being the best alignment. They are not proof of a good or bad alignment, but they give a good indication of the alignment quality.
