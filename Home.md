Welcome to the iEEGLAB wiki!


# 1. Install the iEEGLAB plugin

1) via the extension manager

[to add after release is made]

2) via Github download

<img src="https://github.com/amisepa/iEEGLAB/blob/main/tutorial/images/1_download.png" width="70%" />


3) via Git clone

Navigate to your local eeglab folder (where you installed it) > plugins folder and clone the repo there with: 

`git clone https://github.com/amisepa/iEEGLAB.git`


# 2. Load the tutorial sEEG dataset

Dataset description: 
This sEEG dataset is subject 2 from this BIDS dataset: https://nemar.org/dataexplorer/detail?dataset_id=ds004696
The dataset in brief, patients were resting in the hospital bed, while single pulse stimulation was performed. The stimulation had a duration of 200 μs, was biphasic and had an amplitude of 6mA. See publication here for more detail on the dataset and the Cortico-cortical evoked potentials (CCEP) methods: https://pmc.ncbi.nlm.nih.gov/articles/PMC10538586/
For tutorial purposes, we:
- removed the first 369 s of data before the experiment started, 
- adjusted events timestamps accordingly
- kept only 19 min of experiment data
- downsampled the .mefd dataset from 2048 to 128 Hz
- exported it as an EEGLAB .set dataset

Open MATLAB and open EEGLAB by typing eeglab in your MATLAB command window:

`eeglab`

Navigate to File > Load existing dataset > navigate to eeglab > plugins > iEEGLAB > tutorial > dataset_seeg > select the file named "sub-02_ses-ieeg01_task-ccep_run-01_ieeg.set" > click open 

<img src="https://github.com/amisepa/iEEGLAB/blob/main/tutorial/images/2_load_dataset.png" width="30%" /> <img src="https://github.com/amisepa/iEEGLAB/blob/main/tutorial/images/2_load_dataset2.png" width="50%" />

# 2. Load your 3D electrode coordinates & events from the subject's .tsv files

In EEGLAB, go to the iEEGLAB tab > Load electrode coordinates and events

<img src="https://github.com/amisepa/iEEGLAB/blob/main/tutorial/images/2_load_dataset.png" width="30%" /> <img src="https://github.com/amisepa/iEEGLAB/blob/main/tutorial/images/3_load_tsv_elecs_and_events.png" width="30%" />

Loading electrodes coordinates is mandatory, whereas loading events is optional (if events are already contained by EEGLAB dataset depending on how the data were collected, or if the application is continuous like epilepsy or medical monitoring). 

Click the "Browse" button and select the tsv file containing the sEEG electrodes spatial 3D (XYZ) coordinates, named "sub-02_ses-ieeg01_electrodes.tsv" > click "Open"

<img src="https://github.com/amisepa/iEEGLAB/blob/main/tutorial/images/4_load_elec_coordinates1.png" width="30%" /> <img src="https://github.com/amisepa/iEEGLAB/blob/main/tutorial/images/4_load_elec_coordinates2.png" width="30%" />

Same for the events, Click "Browse" > select the tsv file containing the event markers, named "sub-02_ses-ieeg01_task-ccep_run-01_events.tsv" > Click "Ok"


<img src="https://github.com/amisepa/iEEGLAB/blob/main/tutorial/images/4_load_events1.png" width="30%" /> <img src="https://github.com/amisepa/iEEGLAB/blob/main/tutorial/images/4_load_events2.png" width="30%" /> <img src="https://github.com/amisepa/iEEGLAB/blob/main/tutorial/images/4_load_events3.png" width="30%" />

Note that by default, to make these steps faster and easier, the iEEGLAB plugin will take you to the folder where you loaded the EEGLAB dataset, stored in EEG.filepath. Also, the plugin supports .csv files, if you do not have these .tsv files. IMPORTANT: if your dataset already contains events (stored in EEG.event after loading the data into EEGLAB), you do not need to select a events.tsv file. 

A new EEGLAB interface pops-up automatically to select:
1) electrodes of interest (e.g., if you wish to only analyze a few specific electrodes) 
2) the event field of interest from the .tsv file (by default the code detects the stimulation site by electrode name, but if you wish you can switch to stimulation site by number, or whichever field you may have in your .tsv events file). 
3) the events of interest (if you wish to only analyze specific conditions/events/stimuli). 

Here, we leave the default "All" to include all electrodes and events for subsequent analysis. 

<img src="https://github.com/amisepa/iEEGLAB/blob/main/tutorial/images/5_select_elecs_and_events.png" width="50%" />

And we see the following ouputs in MATLAB's command window:

<img src="https://github.com/amisepa/iEEGLAB/blob/main/tutorial/images/5_cmd_window_outputs.png" width="50%" />



<img width="602" height="538" alt="Screenshot 2025-10-21 at 3 52 33 PM" src="https://github.com/user-attachments/assets/b432d4f7-f688-4597-ac65-ba674580e15e" />

Launch these GUI via one command line:
`EEG = ieeglab_load(EEG);`


iEEGLAB then automatically loads the selected electrode coordinates and events from the two .tsv files, matching them with the iEEG data, runs checks, etc. 


2) Visualize iEEG electrodes in a 3D glass brain space. If you have a Pial Surface file from Freesurfer (generated from participant's MRI), iEEGLAB automatically searches for it in the participant's folder. 

<img width="514" height="450" alt="gui_visualize_electrodes" src="https://github.com/user-attachments/assets/e4eee0e9-d593-4fdd-807b-840ff561338f" />


Via command line: 
`ieeglab_vis_elec(EEG);`

 - eCoG dataset
<img width="600" height="400" alt="Screenshot 2025-10-21 at 3 57 09 PM" src="https://github.com/user-attachments/assets/6bc5c9a1-d5f3-4b36-bc10-254cdebd431a" />

https://github.com/user-attachments/assets/8858e49f-7ec5-47d3-9a8b-036f5f1360a6


- sEEG dataset

<img width="649" height="433" alt="sEEG_glassbrain_pial" src="https://github.com/user-attachments/assets/a96a9f3c-f739-4f31-a06d-5d91629c10b4" />


https://github.com/user-attachments/assets/2c47e3e1-c9de-4553-a21f-6de8d6c11562



If the participant's pial surface file is not available, it falls back to dipfit's standard_BEM (smooth) template. This is of course much less accurate as it does not account for individual differences in brain/head size, shape, etc. 

- eCoG dataset

https://github.com/user-attachments/assets/16da85d0-bbf6-4e8c-b635-69aeed44ac48


- sEEG dataset

<img width="906" height="453" alt="sEEG_glassbrain_nopial" src="https://github.com/user-attachments/assets/c1bb6b58-b9a2-4464-9994-11bf1bbd5bfb" />

https://github.com/user-attachments/assets/c6cdda11-5d8c-4769-b337-95537faf89c1


3) Visualize raw time series and events (sEEG CCEP dataset)

<img width="513" height="446" alt="gui_visualize_time-series_and_events" src="https://github.com/user-attachments/assets/6a413db9-0b2d-48e4-80e9-ab7764060f0a" />

Usual EEGLAB command line: 
`pop_eegplot(EEG,1,1,1);`


# [3. Preprocess your iEEG data](https://github.com/amisepa/iEEGLAB/wiki/3.-Preprocess-iEEG-data)



# [4. Visualize your iEEG event data](https://github.com/amisepa/iEEGLAB/wiki/4.-Visualize-your-iEEG-event-data)



# 5. Run within-subject statistics


