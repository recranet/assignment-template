# Internship assignment template
This is the template that can be used to create the assignment. It is based on a DDEV environment and the use of the Symfony framework.

## Windows
This project requires PHP 8.5 or higher. On Windows we recommend running DDEV on [WSL2](https://docs.ddev.com/en/stable/users/install/ddev-installation/#windows), which provides the right PHP version for you.

If you prefer to work without DDEV, install PHP 8.5 or higher yourself and use the [Symfony CLI](https://symfony.com/download). Check the PHP version before you pick a bundle such as [XAMPP](https://www.apachefriends.org/): an older PHP version cannot install the dependencies. Without DDEV you also need to set your own `DATABASE_URL`, `MAILER_DSN` and `DEFAULT_URI` in a `.env.local` file.

## Usage
This is a template for the application development for the internship assignment. This environment is set up with [DDEV]([https://ddev.readthedocs.io/en/stable/](https://ddev.com/get-started/)). Install this software to make use of this development environment. You need a recent DDEV version that supports PHP 8.5 (this template is tested with DDEV v1.25.1); run `ddev --version` to check and update DDEV if `ddev start` rejects the PHP version.

Create a new personal repository based on this template

![Screenshot 2024-04-09 at 10 34 28](https://github.com/recranet/internship-assignment-template/assets/36085765/90d8b4a0-8d2e-43c2-8677-3158270ee716)

Once you have cloned this repository on your computer, you can use the following commands:

`ddev start` This command starts the local development environment.

`ddev stop` This command stops the local development environment.

To develop in the application, you can use the `ddev ssh` command. This opens a terminal session in the virtual development environment. Here you can run the `composer install` command to install the dependencies and use other symfony commands.

When everything is correctly set up, you will see this homepage at the URL that appears in your terminal after you have used `ddev start`.

   ![Screenshot 2024-04-09 at 10 43 57](https://github.com/recranet/internship-assignment-template/assets/36085765/1973e08f-af3e-4999-925f-5dc1c9546b78)

A basic PHP Symfony project has already been set up in this repository. For more information, read the documentation for the development environment in [DDEV](https://ddev.readthedocs.io/en/stable/) or the PHP framework [Symfony](https://symfony.com/doc/current/index.html).

If you encounter any problems while setting up the development environment, please do not hesitate to contact us!
