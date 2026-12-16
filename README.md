# Programmable Drum Machine

A desktop drum-sequencing application built with Python. It lets you
load percussion samples, arrange them into rhythmic patterns, and play
those patterns as looping beats.

This project is my implementation of the Programmable Drum Machine
introduced in *Tkinter GUI Application Development Blueprints* by
Bhaskar Chaudhary, with additional changes to the interface and
sequencer layout.

## Features

-   **Load audio samples:** Import percussion sounds in `.wav` format.
-   **Create rhythms:** Use the sequencer grid to decide when each sound
    should play.
-   **Control playback:** Play, stop, and loop your patterns.
-   **Adjust tempo:** Change the playback speed using the BPM control.
-   **Manage patterns:** Create and switch between multiple patterns.
-   **Save and load projects:** Store your work and reopen it later.

   Also: There are some sample files I created in the `JerryBeatz` folder, which you can load and play.

## My Improvements

I made a few changes to the original implementation:

-   Recreated the interface with **CustomTkinter** for a more modern
    appearance.
-   Placed the sequencer grid inside a **scrollable frame**. This lets
    the user change the number of units and beats per unit (BPU) without
    the application window continually resizing.

## How the Drum Machine Works

The application has two main working areas:

-   **Sample Loader:** Load `.wav` percussion samples, such as kicks,
    snares, congas, shakers, and cymbals.
-   **Sequencer Grid:** Arrange the sounds into a beat. Each row
    represents a loaded sound, while each column represents a position
    in the sequence.

Click a grid button to activate or deactivate a sound at that position.
When playback starts, the application moves through the columns and
plays the samples assigned to active buttons. At the end of the
sequence, playback returns to the beginning when looping is enabled.

The tempo control (BPM) determines how quickly the sequence plays.
Pattern controls let you work with different rhythmic arrangements in
the same project.

## Getting the Project

1.  Open this project's GitHub repository: **\[INSERT GITHUB REPOSITORY
    URL\]**.

2.  Either download the repository as a ZIP file using **Code → Download
    ZIP**, then extract it, or clone it with Git:

    ``` bash
    git clone [INSERT GITHUB REPOSITORY URL]
    ```

## For Windows Users

A standalone Windows executable is included with the project, so you do
not need to install Python or the project's Python dependencies to run
that version.

1.  Download or clone the repository.
2.  Open the downloaded project folder.
3.  Locate the packaged executable (**`main.exe`**) in the location provided in the
    repository.
4.  Double-click the executable to launch the application.

If Windows displays a security warning, you may need to disable Windows defender to check it. ( This is because windows defender flags non-registered .exe files as viruses. If you're scared of this approach, try the other option of running the script directly.)

## Running The Script Directly (For Users of Other Operating Systems)

The standalone `.exe` is intended for Windows. On other operating
systems, run the application from its Python source code.

### Requirements

-   A compatible Python installation.
-   The external Python packages listed in `requirements.txt`.

### Setup

1.  Download and extract the repository, or clone it using the command
    above.

2.  Install Python if it is not already installed.

3.  Open a terminal in the project folder.

4.  (Recommended) Create and activate a virtual environment:

    **Windows PowerShell**

    ``` powershell
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    ```

    **macOS / Linux**

    ``` bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```

5.  Install the dependencies:

    ``` bash
    pip install -r requirements.txt
    ```

6.  Run the application's main Python script:

    ``` bash
    python main.py
    ```
    

    On systems where the Python command is `python3`, use:

    ``` bash
    python3 PDM_v3_dull_brown.py
    ```

###  Or You Can Open The Script With Your Code Editor And Run It Directly.

## Creating Your First Beat

1.  Launch the application.
2.  Use the Sample Loader to import one or more `.wav` percussion
    samples. (Samples of this can be found in the `loops` folder in the repository.
3.  Find the row corresponding to a loaded sample in the sequencer grid.
4.  Click grid buttons to activate the beats where you want that sound
    to play.
5.  Repeat for other instruments to build up the rhythm.
6.  Set the desired tempo with the BPM control.
7.  Press **Play** to hear the pattern. Use **Stop** to stop playback
    and **Loop** to control repeated playback.
8.  Experiment with different grid positions and patterns to create your
    own rhythms.

## Feedback and Contributions

You are welcome to try the application, explore the source code, and
share feedback. Bug reports, suggestions, and ideas for improvement are
appreciated.

If you encounter an issue, please include: 
- Your operating system.
- Whether you ran the Windows executable or the Python source.
- The steps that led to the issue.
- Any error message displayed.

Thank you for checking out the project!
