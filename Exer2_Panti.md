# Designing a Multimodal Pre-processing Workflow for Emotion-Aware Audio-Visual AI

This project integrates image and audio preprocessing to support a high-fidelity emotion-detection AI. The system, 
EMO-SYNC, analyzes a user’s internal state by synchronizing facial micro-expressions with vocal prosody in a video 
clip scenario.

# Imagine
A patient records a 30-second video check-in. The AI must distinguish between "calm" and "suppressed sadness." 
While the patient's face may appear neutral (masked emotion), the audio may reveal "quivers" in pitch or specific 
frequency changes (leakage), providing a more reliable diagnosis than a single-modality system.

# Preprocessing & Feature Extraction Plan

## Image Preparation Pipeline
The goal is to isolate the face and enhance features relevant to "Action Units" (or muscular movements>).
- **Noise Reduction.** Apply a Gaussian Blur or Median Filter to remove sensor grain while preserving structural edges.
- **Normalization.** Use Min-Max Scaling (dividing pixels values by 255) to ensure consistent intensity ranges across varying light conditions.

**Before**

![img_2.png](img_2.png)

**After**

![img_1.png](img_1.png)


Convolutional Neural Network (CNN) is used for feature extraction to break down a face into mathematical representations.
- **Low-Level Features.** The first few layers of the CNN detect simple structured like edges, lines, and gradients
- **Mid-level Features.** These layers begin to recognize parts of the face, such as the curve of a lip or the arc of an eyebrow.
- **High-level Features.** The final layers represents complex emotional indicators, such as a "scrunched" forehead or "widened" eyes, which map directly to specific emotions like angre or surprise.


## Audio Preparation Pipeline
The goal is to clean the audio for audio analysis.
- **Noise Reduction**: Eliminate steady background hums
- **Silence Removal**: Striping non-vocal segments, focusing the model purely on speech.

**Before**

![img_3.png](img_3.png)

**After**

![img_4.png](img_4.png)

Feature Extraction:
- **MFCCs**: Capture the "timbre" or vocal tract shape.
- **Spectograms**: Provides a 2D "heatmap" of energy over time to detect intensity shirts.
- **Chroma features**: Map the audio to 12 pitch classes to analyze the "musicality" or melodic contour of the patient's speech.

# Mock Dataset Workflow
| Stage       |Input Data Condition|Pre-procesing Applied| Effect on Model|
|-------------|---|---|---|
| Unprocessed | Dim lighting; high background hum | None | Model confuses "fear" with "neutral" due to poor contrast and audio interference. |
| Basic Processing | Same as above | Histogram Equalization & Vad (audio) | Face is clearer, model ignores background noise but still misses micro-expressions. |
| Fully processed | Same as above | CNN & MFCC Extraction | AI detects "tightness" in skin and voice, correctly predicting "Supressed Anger" |

