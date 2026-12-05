[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.on009097-blue)](https://doi.org/10.82901/nemar.on009097)

Resting-state EEG of children with developmental dyslexia before and after 60 sessions of Auto Train Brain neurofeedback
=======================================================================================================================

Participants
- 15 children with developmental dyslexia (DSM-5 criteria, diagnosis confirmed by psychologists/psychiatrists and
  examined by a child neurologist), the experimental group of the Auto Train Brain clinical trial (n = 16; age 7-10 y,
  mean 8.6 y; 15 boys, 1 girl). Individual age/sex are not released to protect anonymity.
- 13 children have both sessions; sub-03 has only ses-pre, sub-10 has only ses-post.

Intervention
- Auto Train Brain: 14-channel theta-suppression neurofeedback (Broca, Wernicke and the left/right channels with the
  highest absolute theta) followed by phoneme-grapheme multisensory learning; ~20 min per session, 3 sessions/week,
  60 sessions in total, Ankara University Faculty of Medicine.

Recording
- Eyes-closed resting state, approx. 2 min, EMOTIV EPOC+ with EMOTIV PRO software.
- 14 channels (AF3 F7 F3 FC5 T7 P7 O1 O2 P8 T8 FC6 F4 F8 AF4), 10-20 positions, CMS/DRL reference,
  internal sampling 2048 Hz, down-sampled on device to 128 Hz.
- ses-pre : before the first neurofeedback session
- ses-post: after the 60th neurofeedback session

IMPORTANT - differences between sessions in the raw files
- ses-pre files were exported from the original software with the DC offset removed and artifacts already attenuated
  (EDF export, 62-117 s).
- ses-post files are the unprocessed EMOTIV PRO EDF files (approx. 4200 uV DC offset, 120-218 s).
- For any pre/post comparison use derivatives/harmonized, where both sessions went through the identical pipeline
  (see its dataset_description.json and qc_summary.tsv; every file retains >= 62 s of clean data, so the first
  30 epochs = 60 s can be used for equal-length analyses).

Files
- Raw EDF: original digital values unchanged; only the 14 EEG channels are kept (counter, gyroscope, contact-quality,
  marker and absolute-timestamp channels were removed).

De-identification
- Names, client numbers, recording dates/times and all free-text fields were removed from file names and EDF headers;
  EDF start date set to 01.01.85 00.00.00. Subject IDs were assigned in random order; the key is held by the PI only.

Ethics
- Approved by the Yeditepe University Clinical Research Ethics Committee (approval no. 71146310-511.06, 2 November 2018);
  the trial was registered with the Turkish Medicines and Medical Devices Agency (TITCK). Written informed consent was
  obtained from all legal guardians. Funding: TUBITAK (project no. 2170172).

Related publications
- Eroglu G, et al. (2020). Changes in EEG complexity with neurofeedback and multi-sensory learning in children with
  dyslexia: A multiscale entropy analysis. Applied Neuropsychology: Child. doi:10.1080/21622965.2020.1772794
- Eroglu G, et al. (2021). A mobile app that uses neurofeedback and multisensory learning methods improves reading
  abilities in dyslexia: A pilot study. Applied Neuropsychology: Child. doi:10.1080/21622965.2021.1908897

Contact: Gunet Eroglu, Bahcesehir University, gunet.eroglu@bau.edu.tr

Code
- code/01_deidentify_edf.py: EDF re-writer used for de-identification
- code/02_harmonize_autoreject.py: harmonization pipeline (derivatives/harmonized)
- code/03_technical_validation.py: technical validation analyses reported in the data paper
