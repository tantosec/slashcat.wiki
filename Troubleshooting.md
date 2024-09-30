# CL_PLATFORM_NOT_FOUND_KHR Error

If you run into this error:

![image](./cuda-error.png)

This can be fixed using the following workaround: https://github.com/NVIDIA/nvidia-container-toolkit/issues/48

# The bot is in a broken state

Try using `@Crackbox kill` to forcefully terminate the worker, and using `@Crackbox status` and `@Crackbox cancel` to remove bad jobs.
If all else fails, delete the database file.