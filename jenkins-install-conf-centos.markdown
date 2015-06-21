Practical guide for installing Jenkins as part of setting up _Continuous Integration (CI)_ server.

This guide can be applied to any Linux distribution, but tested only on Centos 6.6.

# Steps Outline

* [Create bare git repository on server](#git-bare-repo)
* [Jenkins Installation](#jenkins-installation)
* [Jenkins Security Configuration](#jenkins-security-configuration)
* [Jenkins Git Configuration](#jenkins-git-configuration)

# Git Bare Repo
Make sure that the server has Git installed, then follow the [guide to create new bare git repository](git-bare).

You can create a new user called `git` that will be used to create the bare git repo.

## Post Git Init Checks

After creating the new Git bare repository, remember to:
* Check that Git port is accessible through firewall.
* You have added all allowed users passwords in the `.ssh/authorized_keys` file in `git` home directory.
* You can limit ssh access to only `push`/`pull` commands using `git-shell`, which is special login shell that prevents users from using non-git commands when connecting through `ssh` as Git user. Just make sure that this is final step, as this will prevent you from using `su git` command. You can find the needed commands as part of [the official Git documentation Chapter 4.4](http://git-scm.com/book/ch4-4.html)

# Jenkins Installation
Jenkins [official documentation for installation](https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins) covers the basic steps and gotchas that you might face while installing Jenkins.

## Post Installation Checks
* Make sure that Jenkins default port (8080) is open in the firewall configuration.
* Jenkins will try to execute binaries from `/tmp` folder. Make sure that `/tmp` folder is not mounted with option `noexec` using `mount` command. Otherwise (change Jenkins temporary folder](#change-jenkins-temp-folder)

## Change Jenkins Temp Folder
If you have problems starting Jenkins and the log say it can't execute with exception like `InvocationTargetException` "Operation not permitted", most probably you'll need to change the temporary folder that Jenkins uses.

1. Open `/etc/sysconfig/jenkins`.
2. Change the Java options line
   * _From_: JENKINS_JAVA_OPTIONS="-Djava.awt.headless=true"
   * _To_: JENKINS_JAVA_OPTIONS="-Djava.awt.headless=true -Djava.io.tmpdir=$JENKINS_HOME/tmp"
3. Find the `JENKINS_HOME` directory value from the same file (Usually: `/var/lib/jenkins`).
4. Create an empty `tmp` folder inside the `JENKINS_HOME` directory.
5. Make sure that the `tmp` folder is writable by the Jenkins user.
6. Start Jenkins: `service jenkins start`

# Jenkins Security Configuration

By default Jenkins allow anonymous users to do everything.
To tighten Jenkins security we will prevent anonymous user from doing anything.
Only authenticated user will be able to do everything.

For small and medium teams, we will use Jenkin's Own User database. The [official documentation](https://wiki.jenkins-ci.org/display/JENKINS/Standard+Security+Setup#StandardSecuritySetup-Jenkins%27OwnUserDatabase) explains the steps clearly.

To disallow anonymous users from accessing any information on Jenkins, we will use [Matrix-based Security](https://wiki.jenkins-ci.org/display/JENKINS/Standard+Security+Setup#StandardSecuritySetup-MatrixbasedSecurity)

* Uncheck every option from `Anonymous` group.
* Add new group called `authenticated` (all small caps).
* Check every option for `authenticated`
* Make sure you click `Save`

# Jenkins Git Configuration

By default, Jenkins doesn't come with Git plugin. You'll need to find and install the `Git Plugin`, configure Jenkins ssh authorization to access the _bare Git repo_.

* Go To `http://_server_:8080/pluginManager/available`
* Search for `git`
* Select and Install `GIT plugin`
* Restart Jenkins
* Go to `JENKINS_HOME` directory.
* Change user to jenkins: `su jenkins`
* Generate ssh keys: `ssh-keygen`
  * Make sure that the generated key is found at `$JENKINS_HOME/.ssh/id_rsa`
  * The `.ssh` folder has permission `700` and the `id_rsa` file has permission `600`
* Append file `$JENKINS_HOME/.ssh/id_rsa.pub` to git user `authorized_keys` file
* When creating a new workspace, make sure that the authorization is using `jenkins` private key file.

## Jenkins Git Plugin and CentOS 6.6
Jenkins Git Plugin requires git of version `1.7.9` minimum, `1.8.x` recommended. The default git version on CentOs 6.6 is `1.7.1`.

As a workaround, you can use `JGit` a Java git implementation that is bundles with `Git Client` a Jenkins plugin dependency for _Git Plugin_.