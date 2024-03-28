# SCRIPTS Documentation

## Overview
This project utilizes two main scripts designed to filter Alpha Carbons in PDB files (from PDB database or predicted by Alphafold2), a workflow of three scripts to analyze protein structures through persistence barcodes and calculate Wasserstein distances for comparison for Alpha Conplex construction and two scripts to perform the same analysis for Rips Complex construction.

## 1. PDB File Processing Script (pdb.py)

**Description:** This script extracts alpha carbon lines from PDB files. It reads PDB files from a specified directory, extracts alpha carbon lines, and saves them in separate PDB files in an output directory.

**Key Functions:**
- `extract_alpha_carbons_lines(filename)`: Extracts alpha carbon lines from a PDB file.
- `process_subdirectory(subdir_path)`: Processes each subdirectory containing PDB files.

**Usage:**
Execute this script with the following command: `./pdb.py -d /path/to/pdb -o /path/to/output`.

## 2. Alphafold2 Processing Script (alphafold2.py)

## pLDDT Score Filtering Script (`plddt_filtering.py`)

### Overview
This script processes PDB files based on per-residue confidence scores known as pLDDT (predicted Local Distance Difference Test) scores, which are provided in accompanying pickle files. It filters and copies the PDB files, retaining only alpha carbon atoms with pLDDT scores above a specified threshold.

### Key Functions

- The script reads the pLDDT scores from the pickle files and correlates these scores with alpha carbon atoms in the PDB files.

- It applies a threshold to determine the alpha carbon atoms to be retained based on their confidence scores.

- If the percentage of low-confidence alpha carbons is below a certain threshold, all atoms are kept; otherwise, only high-confidence atoms are retained.

- The output is a set of filtered PDB files which are saved to a specified directory and a CSV file with the number of alpha carbones and the mean pLDDT of the structure before and after the process.

**Usage:**
Execute this script with the following command: `./alphafold2.py -d /path/to/pdb_predicted -o /path/to/output`.

## 3a. Protein Structure and Barcode Generation Script

**Description:** This script reads protein structures from PDB files, generates alpha complexes, computes persistence barcodes for 1D and 2D homologies, and saves the results as both PNG images and CSV files.

**Key Functions:**
- `read_coordinates_from_pdb(file_path)`: Extracts 3D coordinates of atoms from PDB files.
- `calculate_alpha_complex(coordinates)`: Uses the GUDHI library to calculate alpha complexes and generate persistence barcodes.
- `process_file(input_path, output_dir, file)`: Main function that orchestrates reading PDB files, generating barcodes, and saving results.

**Usage:**
Run automatically for each PDB file in your dataset to generate persistence barcodes and corresponding CSV files.
Execute this script with the following command: `./topologie.py -ref /path/to/pdb_ref -target path/to/pdb_target -o /path/to/output`

## 4a. Wasserstein Distance Calculation and Visualization Script

**Description:** After generating persistence barcodes, this script calculates the normalized Wasserstein distance between pairs of barcodes to evaluate structural similarities. Results are visualized through heatmaps and density plots.

**Key Functions:**
- `count_alpha_carbons(file_path)`: Counts the number of alpha carbons in a PDB file to use as a normalization factor.
- `calculate_normalized_wasserstein_distance(args)`: Calculates the normalized Wasserstein distance between two sets of persistence barcodes.
- `process_pairs(csv_a_dir, pdb_a_dir, csv_b_dir, pdb_b_dir)`: Processes pairs of CSV files containing barcode data to compute distances.
- `visualize_results(distances, num_files_a, num_files_b, file_pairs, target_files, reference_files)`: Generates and saves visualizations of the distance analyses.

**Usage:**
Use this script to compare the structural similarities of proteins within the BCL2 family, based on their persistence barcodes.
Run automatically.

## 3b. Rips Complexe method

### Overview
This script facilitates the study of protein structures using the Rips complex approach from Topological Data Analysis (TDA). It reads 3D structures from PDB files, computes the Rips complex for the coordinates, and extracts persistence barcodes for homological features in dimensions 1 and 2.

### Key Functions

- `read_coordinates_from_pdb(file_path)`: Reads the 3D coordinates of atoms from a PDB file using the BioPython PDBParser.

- `calculate_rips_complex(coordinates)`: Utilizes the GUDHI library to create a Rips complex from the given set of coordinates and computes the persistence barcodes for dimensions 1 and 2.

- `process_file(input_path, output_dir1, output_dir2, file)`: Orchestrates the reading of a PDB file, the calculation of the Rips complex, and the saving of barcode data into CSV files for further analysis.

**Usage:**
Use this script to compare the structural similarities of proteins within the BCL2 family, based on their persistence barcodes.
Before running, specified input and output path in the script.

## 4b. Wasserstein Distance Calculation and Visualization Script

### Overview
This script implements a workflow for analyzing structural similarities between protein barcodes using Wasserstein distance. The script normalizes the distance calculation by the average number of alpha carbons between two compared proteins, offering a way to equate barcode distances despite differences in protein sizes. 

### Key Functions

- `count_alpha_carbons(file_path)`: Counts the number of alpha carbon atoms within a given PDB file, providing a normalization factor for Wasserstein distance calculation.

- `calculate_normalized_wasserstein_distance(args)`: Computes the Wasserstein distance between two persistence barcodes, normalizes it based on the average alpha carbon count, and handles cases where barcodes are empty.

- `process_pairs(csv_a_dir, pdb_a_dir, csv_b_dir, pdb_b_dir)`: Pairs up barcode files from two sets of proteins, prepares the computation tasks, and utilizes multiprocessing to process them in parallel.

- `visualize_results(distances, num_files_a, num_files_b, file_pairs, target_files, reference_files)`: Creates and saves visual representations of the computed Wasserstein distances, including a density plot and a heatmap for quick visual assessment of structural similarities.

### Usage
Use this script to compare the structural similarities of proteins within the BCL2 family, based on their persistence barcodes.
Before running, specified input and output path in the script.
