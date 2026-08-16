# Venus clouds top polar projection
The following repository contains a Python code that generates polar projections of Venus atmosphere to study the presence of gravity waves. It uses data from level 2 and 3 of LIR's camera onboard of Akatsuki (VCO) JAXA mission. Data is open and available for online download.

This code was developed as part of my Bachelor's Thesis (TFG) in Physics at the University of Seville: "Propagation of Venus' stationary waves over Ovda Regio and Maxwell Montes".


## 📌 Project Overview
The primary goal of this script is to generate mass-processed, high-resolution hybrid polar projections of both the Northern and Southern hemispheres of Venus. It applies robust physical and mathematical filters to raw spacecraft data to prepare it for atmospheric wave analysis.

### Key Computational & Physical Features:
*   **Geometrical Transformation:** Employs `scipy.spatial.cKDTree` and cubic interpolation to map 2D planetary coordinates into optimized polar grids.
*   **Physical Filtering:** Implements limb darkening empirical correction algorithms (using customized coefficients for the LIR instrument developed by other scientific community members) and dynamic thresholding to prevent thermal saturation in extreme percentiles (3rd and 97th).
*   **Memory Optimization:** Designed for mass processing large `.fit` datasets without UI overhead, utilizing native Python garbage collection (`gc`) and forcing the `Agg` matplotlib backend to handle RAM efficiently during loop iterations.

## 🛠️ Requirements
The code is provided as a Jupyter Notebook (`.ipynb`). To run the script, the following libraries are required:
*   `numpy`
*   `scipy`
*   `matplotlib`
*   `astropy`

## 🚀 Usage
1. Open the `venus_polar_projection.ipynb` file in your preferred environment (Jupyter Notebook, JupyterLab, or VS Code).
2. Update the base paths (`BASE_PATH_L2D`, `BASE_PATH_GEO`, and `OUT_PATH`) to point to your local directory containing the Akatsuki `.fit` data (levels L2D and L3DX).
3. Define the target orbit in the `NUM_ORBIT` variable.
4. Execute the cells. The script will automatically scan, filter, project, and save high-DPI polar maps for both hemispheres.

## 📊 Sample Output
The code generates PNG files of polar projections. Several known Venus gravity waves have been found with this code, such as those over the elevated regions of Beta Regio and Atla Regio:

<img width="1919" height="1204" alt="lir_20170114_170820_pic_l2d_v10_polar (1)" src="https://github.com/user-attachments/assets/c8d114c6-5651-4954-9e94-24be2112b32f" />

<img width="1919" height="1204" alt="lir_20170811_045821_pic_l2d_v10_polar (1)" src="https://github.com/user-attachments/assets/fbb3f17b-9f53-479b-972c-42a95e763d58" />

## 💡 Alternatives to this code
Changes in physical filtering parameters can create different output samples. Previous versions of this code used parameters that enhanced the thermal difference between Venus vortices and the surrounding atmosphere, allowing the observation of polar vortices. 

South pole vortex:
<img width="1985" height="1146" alt="lir_20200608_150011_pic_l2d_v10_proyeccion (1)" src="https://github.com/user-attachments/assets/d8ae4dd7-d0a3-431b-a5d9-ea817394e292" />

North pole vortex: FIRST OBSERVATION SINCE 1979 PIONEER VENUS NASA MISSION ‼️
<img width="1985" height="1146" alt="lir_20230301_010013_pic_l2d_v20_proyeccion (1)" src="https://github.com/user-attachments/assets/0e474f49-5574-48ab-a152-f89d5f8ef0f1" />
