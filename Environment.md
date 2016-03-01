## Development Environment

How to set up the enviornment for development.

This project makes use of virtual machines via Oracle Virtual Box and Vagrant. It's super easy to get a local version of this application up and running.

- Download and install [Oracle VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- Download and install [Vagrant](https://www.vagrantup.com/downloads.html)
- Download and install [Composer](https://getcomposer.org/download/)
- Use [git](https://git-scm.com/) to clone this repo down to someplace on your machine `git clone https://github.com/IronCountySchoolDistrict/iep-printing-php.git iep-printing-php`.
- Navigate into the project root. `cd iep-printing-php`
- Run `composer install`
- Run `vagrant up`. This will take a while the first time. 10 - 15 minutes on my machine.
- Edit your `hosts` file and add this `192.168.10.10 iep.dev` line at the end of the file.
- Go to `iep.dev` in the browser and Bam~! There it is. You should see some kind of whoops error page because the homepage requires valid parameters and you still need to set up your configuration values.

Next step is to configure your development enviornment variables by editing the `.env` file. Take a look at the [Configuration](https://github.com/IronCountySchoolDistrict/iep-printing-php/wiki/Configuration#iep) wiki page on how to set that up. Don't use the production PowerSchool values for your configuration setup. Use a test version instead.
