# Script Setup #

Your Script should look something like this:
```
public class Script : BaseScript
{
    private ILoggingService _loggingService;
    private IUnitOfWorkManager _unitOfWorkManager;
    private IServiceName _serviceName;

    public Script()
    {
        EventHandlers.Add("onServerResourceStart", new Action<string>(OnServerResourceStart));
        EventHandlers.Add("playerConnecting", new Action<Player, string, CallbackDelegate>(OnPlayerConnecting));
    }

    private void OnServerResourceStart(string resource)
    {
        if (API.GetCurrentResourceName().Equals(resource, StringComparison.CurrentCulture))
        {
            UnityHelper.Start();
            _loggingService = ServiceFactory.Get<ILoggingService>();
            _unitOfWorkManager = ServiceFactory.Get<IUnitOfWorkManager>();
            _serviceName = ServiceFactory.Get<IServiceName>();
            _loggingService.Initialize(ConfigUtils.GetAppSettingInt32("LogFileMaxFileSizeBytes", 10000));
            _loggingService.Error("SCRIPT SETUP");
        }
    }
    
    private void OnPlayerConnecting([FromSource] Player player, string playerName, CallbackDelegate setKickReason)
    {
        using (var unitOfWork = _unitOfWorkManager.NewUnitOfWork())
        {
            var entities = _serviceName.Get();
            
            // Do something with the entities
            
            try
            {
                unitOfWork.Commit();
            }
            catch(Exception e)
            {
                unitOfWork.Rollback();
                _logginService.Error(e);
            }
        }
    }
}
```
If you don't want to use the Logging Service to write logging info to a separate text file, then just don't include those lines.

Then make sure your resource manifest at least includes your script library:
```
server_scripts {
    "Script.net.dll"
}
```
Here, server_scripts was used as an example, but would be the same with client_scripts.

Then make sure your resource folder includes these files:
- __resource.lua
- CitizenFX.Server.dll
- CommonServiceLocator.dll
- EFCache.dll
- EntityFramework.dll
- EntityFramework.SqlServer.dll
- **I18N.dll**
- **I18N.West.dll**
- **Mono.Data.Tds.dll**
- **System.Data.OracleClient.dll**
- Unity.Abstractions.dll
- Unity.Configuration.dll
- Unity.Container.dll
- Unity.Interception.Configuration.dll
- Unity.Interception.dll
- Unity.RegistrationByConvention.dll
- Unity.ServiceLocation.dll
- Config.net.dll
- DI.net.dll
- Domain.net.dll
- IOC.net.dll
- Services.net.dll
- Utilities.net.dll
- Script.net.dll

Here, CitizenFX.Server.dll was used as an example, but would be the same with CitizenFX.Client.dll.

Note the libraries in bold. These are extra libraries that must be included in the resource folder for FX Server to work with Entity Framework and a SQL Server database. These libraries are included in the Externals folder, so don't forget to copy them over.