There are four different types of alignment functions implemented.

- target_align: Uses one target file and aligns against a directory.
- align_files: Aligns each file given against each other file.
- align: Aligns all files in directory against other files in directory.
- fine_align: Takes a recognition from above as input and does a finer alignment with max_lags.

All functions support the parameters for each of the recognizes. If you give parameters that are only used for a different technique, they are ignored. For more details on the parameters for each technique, look at the function docs or [Recognition Results Explanation](https://github.com/benfmiller/audalign/wiki/Recognition-Results-Explanation).

Fine_align cannot be used without one of the other align functions. Max_lags is the maximum offset in seconds, so it narrows the alignment. Correlation is the most accurate time-wise, so it is the default for fine_align. Fingerprinting is usually the best bet for finding the correct alignment, so using both techniques gets the best of both techniques. If you want to use the second best alignment from the regular align funcitons, match_index will reorder them.

# Results

Only fine_align has the "fine_match_info" key. The three regular alignments all have the same output.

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
    }
}
```
