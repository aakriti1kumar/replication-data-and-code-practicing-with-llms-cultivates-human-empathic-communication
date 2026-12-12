# Data and Replication Code for Practicing with LLMs Cultivates Human Empathic Communication

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25114400.svg)](https://doi.org/10.5281/zenodo.25114400)

We study whether practicing with LLM role-playing partners and receiving personalized feedback from an AI coach improves people's empathic communication. The repository contains data from a preregistered randomized experiment with 968 participants and 2,904 conversations and two human preference studies with 1,500 pairwise judgments each.

## Repository Contents

- `analysis.ipynb`: Main replication notebook with all analyses and figures.
- `data/experiment_1.csv`: Messages and conversation measures from the Lend an Ear training experiment, including the alternative Luna and Haiku ratings.
- `data/experiment_2.csv`: Trial data from the first human preference study.
- `data/experiment_3.csv`: De-identified trial data from the second human preference study. Each of 150 raters judged 10 pairs. Each of 500 pairs contains the same supporter's first and third conversations. The file includes both transcripts, ratings, trial metadata, and supporter-level reliable-change measures. IDs are specific to this study.
- `data/elo_rankings.csv`: Elo rankings for conversations.
- `data/all_themes.csv`: Sentence labels and kSAE assignments for Lend an Ear. Each assigned sentence has one row per theme. A blank `theme_id` identifies an unassigned sentence.
- `data/conversation_novelty.csv` contains conversation-level averages of message novelty relative to other participants in the same scenario, used in Figure 5A.
- `data/pangram_scores.csv` contains Pangram’s AI-like percentage scores for sharer and supporter messages by conversation, used in Figure 5B.
- `data/novelty_benchmark.csv` contains between-conversation message novelty scores for human conversations before and after training and for simulated AI conversations, used in Figure 5C.
- `data/simulated_ai_conversations.csv`: Simulated conversations from four AI models, their six empathy scores, and the two nearest revised kSAE concepts per supporter sentence in `ksae_sentence_matches_json`. Sentence locations use 1-based turn and sentence indices. Matches are ordered by cosine similarity.
- `data/human_model_concept_counts.csv`: Supporter sentence counts by group and Level 2 strategy for Supplementary Table 6. The counts include all labeled simulated AI sentences and the labeled human sentences with a kSAE assignment.

