The Audio Agent is a process on the endpoint device that connects to the Main Server and provides ability of playing and recording through this particular device to the system.

# Authentication

Before the Audio Agent is able to interact with the Main Server it must authenticate. The procedure is as follows:
1. Audio Agent is started with endpoint-specific parameters set, such as name and address of the Main Server
> The address of the Main Server could be automatically obtained by using zeroconf.
2. For the first time the Audio Agent generates key
3. It attempts to authenticate with the Main Server using its key
4. The Main Server allows to register within the system with "Pending registration" resulting authentication state
> The Audio Agent is not allowed to access any APIs of the Main Server in "Pending registration" state
5. Administrator can approve registration on the special web page of the Home Audio System.