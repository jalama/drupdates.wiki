<h1>Errors</h1>

If you receive the following error (likely caused by using an unsigned cert on an internal application)
<code>
InsecurePlatformWarning: A true SSLContext object is not available. This prevents urllib3 from configuring SSL appropriately and may cause certain SSL connections to fail. For more information, see https://urllib3.readthedocs.org/en/latest/security.html#insecureplatformwarning.
  InsecurePlatformWarning

</code>

You can try to run the following PIP command

<code>
sudo pip install pyopenssl ndg-httpsclient pyasn1
</code>