1. Install WLS on your Windows 10 machine (in this howto with Ubuntu, but you can choose other distribution if you like it), using the following link: https://docs.microsoft.com/en-us/windows/wsl/install-win10
1. On the command prompt, type Bash and you should see Linux command prompt
1. Update your WLS local package repositories, by typing:
    `sudo apt-get update
1. Install Node.js (here v9.x, in the future a newer version could be required):

    `curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -`

    `sudo apt-get install -y nodejs`
1. Check that your npm version is the same on your Windows prompt and at your Linux prompt:

    `npm --version`

1. Now, your WLS is ready. Exit Linux command prompt:

    `exit`

1. In order to run npm commands in WLS, you should wrap them with `Bash` command. For exmple, steps 9 and 10 of [[How to start developing HQ]] should look like:

    - `cd ../frontend`
    - `bash -c "npm install"`
    - `bash -c "npm run build"`
    - `bash -c "npm run test"`

