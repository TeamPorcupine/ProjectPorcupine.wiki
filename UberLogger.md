In this project, [UberLogger](https://github.com/bbbscarter/UberLogger) is used instead of `Debug.Log()` and its variations. It allows the use of channels to filter debug messages.

## Using UberLogger in the Editor

To view the UberLogger go to Window -> Show Uber Console. You can select a channel by clicking the buttons at the top.

## Using UberLogger in Code

To use UberLogger in your code you type `Debug.ULogChannel(string channel, string message);`. `channel` is the log channel that the message will appear in. `message` is the debug message. For example, if you typed

`Debug.ULogChannel("Testing", "This is a test message");`

you would see:

![UberLogger Output](http://i.imgur.com/L7pcUWF.png)

`Debug.ULogWarningChannel()` and `Debug.ULogErrorChannel()` work in the same way.