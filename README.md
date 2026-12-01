# Bassline Recommender

A Gemini-powered assistant that recommends bass songs similar to one you name, adjusted for difficulty, technique, genre, or tempo. It picks from a curated 61-song dataset and explains each pick.
Created for DSA-495 (005).

## Running the Agent
1. Open the notebook in Google Colab.
2. Add your Gemini API key to Colab Secrets as `basslinekey`.
3. Put `basslines.csv` in Google Drive at `MyDrive/bassline_project/` (or change `CSV_PATH`).
4. Run all cells top to bottom. The last cell starts a chat; type `quit` to stop.

## Try
- "Songs like Higher Ground by RHCP, but easier"
- "Something like Another One Bites the Dust" (not in the dataset, so it asks you to confirm a profile first)
- "What slap songs do you have under difficulty 6?"

## Notes
- Uses the free Gemini tier (15 requests per minute), so the notebook pauses between messages.
- Full evaluation and limitations are in the write-up section of the notebook.
