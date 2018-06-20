## Debug Logs Output

If you find a trouble on the SDK introduction, you can find the specific cause by outputting debut logs. 
Please do not output logs when you release application.


- Set the log output flag.
	- Other than video reward 
		- Write the following in the code.
    
    ```
    adView.setLogPriority(GNAdLogger.INFO);
    ```
	- Video Reward
		- Write it in `<application>` of the manifest file.
    
    ```
    <meta-data
        android:name="jp.co.geniee.gnadsdk.rewardvideo.gnslogger.priority"
        android:value="DEBUG" />

    ```

- Log output flag setting list

    |  Other than video reward   |  Video Reward  |  Output Level  |
    |---------------- |------------|------------|
    GNAdLogger.INFO | android:value="INFO"| Output All logs
    GNAdLogger.WARN | android:value="WARN"| Output "WRAN" and "ERROR"
    GNAdLogger.NONE | android:value="NONE"| Not Output logs

