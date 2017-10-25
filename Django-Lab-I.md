[Install Django 1.11](https://docs.djangoproject.com/en/1.11/intro/install/) on your computer and complete the first two parts of the "Writing your first Django app" [official tutorial](https://docs.djangoproject.com/en/1.11/intro/).

If you are going to use our lab machines, you need to install miniconda first in your local account since you don't have root permissions. I suggest using conda on your own computers also to get used to virtual environments. 

* First [install](https://conda.io/docs/user-guide/install/index.html) miniconda. Don't forget to open a new terminal after installing, to be able to use the `conda` command.
* Create a new environment with latest Python:
  
  `conda create --name first_app python=3.6`
* Switch into this new environment:

  Windows: `activate first_app`

  Linux: `source activate first_app`
* Install django in the new environment

  `conda install django`

* Use [conda manuals](https://conda.io/docs/user-guide/getting-started.html) for further information if you need.

Now you are ready to follow the steps in the Django tutorials.