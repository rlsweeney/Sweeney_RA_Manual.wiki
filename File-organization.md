## GitHub
- All of our code will be stored on GH
    - `code/build` folder houses code used to clean data
    - `code/analysis` houses code that takes clean data and, for example, runs regressions
- Where possible, we will also store all research output on GH (ie regression output, tables and figures)
    - structure `output/tables`, `output/figures`, etc
    - Remember to tell Git LFS to track large binary files (images, dta files, etc) **BEFORE** adding them
- I also often store notes, writeups, etc here

## Dropbox 
- GitHub is not great for storing large files [it has a 100 MB limit]. So we will store large files and data files on dropbox. 
- All of our raw data will be stored in the dropbox `data` folder
    - **No manipulated files should go on this folder**
    - the `build` code should provide a clear and complete map between raw data and what we end up using
    - if you must alter raw data for some reason, store a readme file in the data folder. 
- Cleaned data files are stored in the `generated_data` folder
    - this is where `build` files output 
    - no other intermediate datasets should be stored on dropbox
    - i suggest you make a temporary directory on your hard drive to store these files


