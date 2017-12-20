## GitHub
- GH will be be primarily used to house code
- in the code folder:
    - `build` folder houses code used to clean data
    - `analysis` houses code that takes clean data and, for example, runs regressions

## Dropbox 
- GitHub is not great for storing large files
- All of our raw data will be stored in the data folder
    - **No manipulated files should go on this folder**
    - the `build` code should provide a clear and complete map between raw data and what we end up using
    - if you must alter raw data for some reason, store a readme file in the data folder. 
- Cleaned data files are stored in the `generated_data` folder
    - this is where `build` files output 
    - no other intermediate datasets should be stored on dropbox
    - i suggest you make a temporary directory on your hard drive to store these files
- All tables and figures are stored in the `output` folder (under the relevant subdirectory)



