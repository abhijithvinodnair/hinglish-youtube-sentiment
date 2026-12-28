# Reading the room: Hinglish YouTube comment sentiment and triage

A data analytics capstone that classifies the sentiment of Hinglish (Hindi-English) YouTube comments and ranks them, so a creator knows **what to read first**.

## Problem
Creators cannot read every comment. Hinglish has no standard spelling, which makes it hard for standard English sentiment tools.

## Approach
Clean data → EDA → classical ML and a neural network → test on unseen comments and entirely new videos → priority reading list → Gemini briefing

## Repository
| File | Contents |
|---|---|
| [hinglish_youtube_capstone.ipynb](hinglish_youtube_capstone.ipynb) | Full analysis with results |
| [Project_Report.docx](Capstone_Project_Report.pdf) | Project report |
| [Presentation.pptx](Capstone_Presentation.pdf) | Slides |
| [yt_hinglish_comments_dataset.csv](yt_hinglish_comments_dataset.csv) | Dataset copy |
| [metrics.json](metrics.json) | Results from the run |
| `00_workflow.png` to `08_triage.png` | Charts |

## Results
| Measure | Value |
|---|---|
| Test macro F1 | 0.67 |
| Macro F1 on entirely new videos | 0.60 |
| Negative comments found by reading the top 30% | 54% |

![Priority reading curve](08_triage.png)

## Run it
1. Open the notebook in Google Colab.
2. Sign in to a Google account. The GenAI section uses Colab's built-in Gemini access, so no API key is needed.
3. Choose *Runtime → Run all*. The dataset downloads automatically.

## Limitations
- Labels measure sentiment, not toxicity, and come from a single annotator.
- The data covers 23 entertainment videos. The date the comments were written is not stated.
- Some identity terms are associated with negative comments in this data, so a fairness check is needed before real use.
- This is a reading aid, not an automatic moderation tool.

## Credits
- **Dataset:** [Hinglish YouTube Comments Sentiment Dataset](https://huggingface.co/datasets/shae2977/hinglish-youtube-sentiments-dataset) by shae2977, 2026, CC-BY-4.0. The CSV copy here is unmodified.
- **AI assistance:** An AI coding assistant helped draft the code and documentation.
