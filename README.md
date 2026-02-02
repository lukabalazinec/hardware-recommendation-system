### Hardware Recommendation System
This project implements an expert system for selecting computer hardware configurations based on user requirements. Users specify the intended use case (gaming, office work, or rendering), preferred manufacturer, and budget range, after which the system applies rule-based reasoning over a deductive database to generate a valid and compatible hardware configuration. The logical inference is handled using SWI-Prolog, while Python provides the graphical user interface and integrates user input with Prolog queries. The application also allows users to modify individual components, estimate gaming performance through FPS simulations, manage an inventory of components, and export configurations for further use.

### Instructions for Running the Application
1. To run the application, it is necessary to download the ```main.py``` and ```baza.pl``` files, as well as the additional font files
2. All files must be stored within the same directory
3. The application is started from the terminal by navigating to the project directory and running the command: ```python3 main.py```

### Required Dependencies
- Python packages for working with a graphical user interface: ```sudo apt install python3 python3-pip python3-tk -y```
- Python libraries for working with Prolog and generating PDF files: ```pip3 install pyswip fpdf```
- SWI-Prolog: ```sudo apt install swi-prolog```
