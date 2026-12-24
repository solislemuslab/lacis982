---
title: "How to use Google Colab"
---

# How to use Google Colab

We use Google Colab on April 1 and April 15. It is a free website that runs code in your browser: R on April 1 and Python on April 15. You don't need to install anything or know either language. Use a laptop rather than a phone, with a recent version of Chrome, Firefox or Safari.

- **April 1:** [build the Indo-European tree and network](https://colab.research.google.com/github/solislemuslab/lacis982/blob/main/notebooks/nakhleh-exercise.ipynb)
- **April 15:** [reconstruct the words of an ancestor](https://colab.research.google.com/github/solislemuslab/lacis982/blob/main/notebooks/jager-exercise.ipynb)
- **Optional practice, after April 15:** [the longer computer tutorial](https://colab.research.google.com/github/solislemuslab/lacis982/blob/main/notebooks/computer-tutorial.ipynb)

## Starting a notebook

1. **Open the notebook** with the link above. It is a page with text and grey boxes of code. You can ignore the "Open in Colab" button at the top of the page, because you are already in Colab.
2. **Sign in.** If you see a "Sign in" button at the top right, click it and use your Google account. If your school account is not allowed to use Colab, use a personal Google account.
3. **Save your own copy.** Open the **File** menu and choose **Save a copy in Drive**. The copy opens in a new tab. Work in the copy and close the original tab, because changes to the original are not saved.
4. **Run the Setup.** Under the heading "Setup" there is one box of code (two in the optional tutorial). Click the box, then press **Shift + Enter** or click the play button (▶) at its left edge. The first run can take a minute, because Colab has to start a computer for you. On April 1 it takes a few minutes, because it also installs phangorn, the program that builds the trees.
5. **If you see a warning** that the notebook was not authored by Google, click **Run anyway**. Colab shows this for notebooks that other people wrote. This one comes from our class.
6. **Wait until you see "Setup is done."** In the optional tutorial, it appears after you run the second box.
7. **Keep going down the page.** Read the text and run each box in order. Wait for one box to finish before you run the next.

For the exercises, click inside a box, change the text, and run the box again. Click "Answer" to check yourself.

Colab saves your copy in Google Drive as you work. To be sure, choose **Save** in the **File** menu before you leave.

## Coming back to a notebook later

1. Open **your copy**. It is in [Google Drive](https://drive.google.com), in a folder called "Colab Notebooks".
2. **Run the Setup at the top again.** Your text and results are still on the page, but Colab has cleared its memory, so the code does not work until you do this.
3. Go to the part where you stopped, and run the boxes from the start of that part.

## If something goes wrong

- **You see `NameError`, `object not found` or `could not find function`:** a box above was skipped. Run the Setup again, then the boxes of the part you are in, from its start.
- **Colab says that it disconnected:** this happens when you leave the page idle. Reconnect, then run the Setup and the boxes of the part you are in again.
- **Colab asks you to restart the session during the Setup of the optional tutorial:** agree, then run the second box.
- **A box never finishes, or nothing makes sense any more:** open the **Runtime** menu, choose **Restart session**, and run the boxes again from Setup.
- **You changed some code and can't undo it:** open the notebook again with its link at the top of this page and make a new copy.
