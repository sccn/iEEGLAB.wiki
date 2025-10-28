Welcome to the iEEGLAB wiki!


# 1. Installing the iEEGLAB plugin

1) via the extension manager

[to add after release is made]

2) via Github download

<img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/1_download.png" width="70%" />


3) via Git clone

Navigate to your local eeglab folder (where you installed it) > plugins folder and clone the repo there with: 

`git clone https://github.com/amisepa/iEEGLAB.git`

Note: once the iEEGLAB repository is inside the eeglab>plugins folder, eeglab will add the paths to the plugin and functions automatically when you launch EEGLAB. Otherwise, you can also clone/place the iEEGLAB folder somewhere else on your computer and manually add the path to the folder in MATLAB (if preferred).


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

We end up with 16 electrodes and 169 (single-pulse stimulation) events. 

Open MATLAB and open EEGLAB by typing eeglab in your MATLAB command window:

`eeglab`

Navigate to File > Load existing dataset > navigate to eeglab > plugins > iEEGLAB > tutorial > dataset_seeg > select the file named "sub-02_ses-ieeg01_task-ccep_run-01_ieeg.set" > click open 

<img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/2_load_dataset.png" width="30%" /> <img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/2_load_dataset2.png" width="50%" />

# 2. Load your 3D electrode coordinates & events from the subject's .tsv files

In EEGLAB, go to the iEEGLAB tab > Load electrode coordinates and events

<img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/2_load_dataset.png" width="30%" /> <img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/3_load_tsv_elecs_and_events.png" width="30%" />

Loading electrodes coordinates is mandatory, whereas loading events is optional (if events are already contained by EEGLAB dataset depending on how the data were collected, or if the application is continuous like epilepsy or medical monitoring). 

Click the "Browse" button and select the tsv file containing the sEEG electrodes spatial 3D (XYZ) coordinates, named "sub-02_ses-ieeg01_electrodes.tsv" > click "Open"

<img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/4_load_elec_coordinates1.png" width="30%" /> <img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/4_load_elec_coordinates2.png" width="30%" />

Same for the events, Click "Browse" > select the tsv file containing the event markers, named "sub-02_ses-ieeg01_task-ccep_run-01_events.tsv" > Click "Ok"


<img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/4_load_events1.png" width="30%" /> <img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/4_load_events2.png" width="30%" /> <img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/4_load_events3.png" width="30%" />

A new EEGLAB interface pops-up automatically to select:
1) electrodes of interest (e.g., if you wish to only analyze a few specific electrodes) 
2) the event field of interest from the .tsv file (by default the code detects the stimulation site by electrode name, but if you wish you can switch to stimulation site by number, or whichever field you may have in your .tsv events file). 
3) the events of interest (if you wish to only analyze specific conditions/events/stimuli). 

Here, we leave the default "All" to include all electrodes and events for subsequent analysis. 

<img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/5_select_elecs_and_events.png" width="50%" />

And we see the following outputs in MATLAB's command window:

<img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/5_cmd_window_outputs.png" width="50%" />

iEEGLAB automatically loaded the electrode XYZ coordinates and events from the two .tsv files, matched the electrode labels to ensure the spatial coordinates match the correct electrode (with 2 fallback methods for best success), runs checks, etc. Here we can see that 100% of electrodes were matched. 
Note that by default, to make these steps faster and easier, the iEEGLAB plugin will take you to the folder where you loaded the EEGLAB dataset. Also, the plugin supports .csv files, if you do not have these .tsv files. IMPORTANT: if your dataset already contains events (stored in EEG.event after loading the data into EEGLAB), you do not need to select a events.tsv file. 


You can launch all these steps via one command line:
`EEG = ieeglab_load(EEG);`



# 4. Visualize the iEEG electrodes on a 3D glass brain

The tutorial dataset comes with the necessary Pial Surface files (one for each hemisphere) generated by Freesurfer from the subject's T1 MRI, we just need to select them from the iEEGLAB interface. How to generate these surface files with Freesurfer is shown later (a process which can take several hours of computation). 

Go to the iEEGLAB tab in EEGLAB > Click on "Visualize electrodes" > Select the two pial.surf files (using the CTRL/COMMAND key to select both; note that "L" and "R" indicate left/right hemispheres, respectively) > Click Open > The glass brain figure appears, showing the 16 sEEG electrode sites located in the right hemisphere.

<img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/6_vis_elecs1.png" width="40%" /> <img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/6_vis_elecs2.png" width="40%" />
<img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/6_vis_elecs3.png" width="50%" />
<p align="center">
  <img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/6_vis_elecs3_opt.gif" width="70%">
  <br>
  <em>Interactive 3D rotation of the glass brain and electrodes</em>
</p>



Launch the visualization via one command line:   `ieeglab_vis_elec(EEG);`

NOTES: this is the reduced dataset for tutorial purposes, but the full dataset has  256 electrodes spread out in both hemispheres. The iEEGLAB plugin only plots one hemisphere if all available electrodes are located in only one hemisphere). This is what the full dataset looks like: 
<img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/6_vis_elecs4.png" width="40%" />

If the surface files are not available, the plugin falls back to dipfit's standard_BEM (smooth) template. This is of course much less accurate as it does not account for individual differences in brain/head size, shape, etc. To generate the surface files via Freesurfer, see sections below. 



# 5. Preprocess the iEEG data

1) Navigate again to the iEEGLAB tab > click on "Preprocess iEEG data" 
2) A new interface pops-up to select some preprocessing parameters. 

<img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/7_preprocess1.png" width="40%" />

<img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/7_preprocess2.png" width="40%" />

<img src="https://raw.githubusercontent.com/amisepa/iEEGLAB/main/tutorial/images/7_preprocess3.png" width="40%" />



# 6. Data visualizations


Usual the default EEGLAB command line:  `pop_eegplot(EEG,1,1,1);`

https://github.com/user-attachments/assets/63c46bab-6a1a-40b4-9643-da1e679fe3d0


Single trials mode:
<img width="1258" height="849" alt="Screenshot 2025-10-22 at 4 39 31 PM" src="https://github.com/user-attachments/assets/98d67962-51ac-467b-aa28-8a06ab79cded" />

Also option to do my plot of everything:
<img width="1382" height="854" alt="image" src="https://github.com/user-attachments/assets/937c6d68-b5d7-41f8-bbc8-d3528efc8177" />

Or single trials + trimmed mean (red) of a given electrode:
<img width="1301" height="877" alt="image" src="https://github.com/user-attachments/assets/11215f1f-b761-4ed8-b3a4-0ec57b5c58ae" />


Quick try of ICA on iEEG data

Times series of the independent components: 
<img width="1441" height="635" alt="ieeg_ica_times_series" src="https://github.com/user-attachments/assets/2530b6cf-ed01-484a-9e7e-883f13e3ff7e" />

ERP of the first 10 components:
<img width="1305" height="840" alt="ieeg_ica_erp_10comps" src="https://github.com/user-attachments/assets/d674d2b4-3ef8-4bd4-91ce-f096472ab497" />



# 7.1. Run within-subject statistics with EEGLAB built-in functions



# 7.2. Run within-subject statistics using the Canonical Response Parameterization (CRP) method by Miller et al. (2023)

[in dev]


# 7.3. Run within-subject statistics using the LIMO-EEG plugin

[in testing]



# 4-bis - generate brain surface files from T1 MRI files using Freesurfer (in dev)

FreeSurfer (only if you need to generate new brain surface files from subjects' raw T1 MRI data for visualization)

Install XQuartz: https://www.xquartz.org/

Download FreeSurfer from the official site: https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall

MAC: Right-click the .pkg file in Downloads → Open --> If macOS Gatekeeper blocks the FreeSurfer installer: 2.1) go to: Apple Menu → System Settings → Privacy & Security 2.2) Scroll down until you see a message like: “‘freesurfer-macOS-darwin_arm64-8.1.0.pkg’ was blocked because it is not from an identified developer.” 2.3) Click “Allow Anyway”. 2.4) Control-click the .pkg file again and choose Open → then click Open in the new dialog. It will now install normally.

Once FreeSurfer is installed, you’ll want your terminal to automatically load its environment variables (like FREESURFER_HOME, SUBJECTS_DIR, etc.) every time you open a new Terminal window.

