This script is designed to generate vCard files (.vcf) for individuals with multilingual details. It automates the process of creating vCard files with information like full name, email, title/position, and a profile picture encoded in Base64.

Features:

    Multilingual Support: The script supports both Serbian and English languages for generating vCard files.

    Dynamic URL Generation: The URLs in the vCard can be generated based on the language, and Serbian characters are appropriately converted.

    Easy Customization: Users can input their full name, title in both Serbian and English, and an image URL. The script then creates vCard files with the specified details.

# How to Use:

## Clone the Repository:

`git clone https://github.com/igorsebesic/vcard-generator.git`

## Install Dependencies:

`pip install -r requirements.txt`

### Run the Script:

`python vcard_generator.py`

    ### Enter Details:
        Input your full name.
        Input your title/position in Serbian and English.
        Input the URL of your profile picture.

    ### Generated Files:
        vCard files will be created for both Serbian and English languages.
        Files will be saved in the 'Desktop/example' directory.

Feel free to use and modify the script according to your needs. For any issues or improvements, please open an issue or submit a pull request.