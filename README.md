# French Medical OCR

**Early prototype · One image in, one UTF-8 text file out**

The project turns images of printed French medical text into plain text that a reviewer can compare with the original. It focuses on transcription. It leaves interpretation and corrections to the reviewer.

## What matters in a transcription?

Consider the synthetic phrase **« Absence de fièvre »**. A search for *fièvre* could find the document even if the transcription omitted *Absence de*. A successful keyword search would miss a significant error. The evaluation therefore needs to check complete phrases as well as individual characters.

## Processing one image

```mermaid
flowchart TD
    A["Preselected French medical image"] --> B{"Single readable page?"}
    B -->|"No"| C["Report the input for review"]
    B -->|"Yes"| D["Apply image orientation and extract French text"]
    D --> E{"Nonempty transcription?"}
    E -->|"No"| C
    E -->|"Yes"| F["Preserve recognized characters and line breaks"]
    F --> G{"Output name available?"}
    G -->|"Yes"| H["Save one UTF-8 text file"]
    G -->|"No"| I["Protect existing transcription and report conflict"]
```

## Output and failure handling

| Input | Result |
| --- | --- |
| `page.png` | `page.png.txt` |
| `page.jpg` | `page.jpg.txt` |
| A repeat submission to the same destination | Existing text stays unchanged |
| Unreadable image or empty OCR result | Report the failure and continue with the next image |

Keeping the image extension lets a reviewer trace a transcription back to its source when two images share a base name. The pipeline expects preselected French medical material. Automatic language and medical-domain classification are outside the current scope.

## Evaluation plan

A first local check used synthetic printed French text. Representative document benchmarks are pending.

| Question | Planned measurement |
| --- | --- |
| How often does extraction yield a file? | Successful outputs and failures across all submitted images |
| How closely does text match the reference? | Character and word error rates against manually checked transcriptions |
| Which changes need special attention? | Separate review of negations, accents, decimal commas, numbers and units |
| How long does processing take? | Median and 95th percentile time per image, with hardware and image dimensions documented |

The benchmark will report failures alongside transcription quality so that unreadable pages remain visible. Handwriting and complex page layouts have not been validated.

This repository contains documentation only. Source code, input images and output files stay outside the showcase. Verify text against the original before relying on it.
