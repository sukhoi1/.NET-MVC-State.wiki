> Go to: https://github.com/sukhoi1/.NET-MVC/wiki/3.-State-Data

* Web.confg (previous topic)
* Application State
* Session State (session data and session state)
* Cache data
* Cache markup
* Static variables
* [ViewBag, ViewData, TempData, HttpContext.Items](https://github.com/sukhoi1/.NET-MVC/wiki/3.-State-Data)
* Stateful ASP.NET

### Note:  System.Web.HttpApplicationState implements NameObjectCollectionBase  contains ArrayList _entriesArray; Get: return (NameObjectEntry)_entriesArray[index].Value;
http://www.dotnetframework.org/default.aspx/4@0/4@0/DEVDIV_TFS/Dev10/Releases/RTMRel/ndp/fx/src/CompMod/System/Collections/Specialized/NameObjectCollectionBase@cs/1305376/NameObjectCollectionBase@cs

### Note: For every single property write the whole list is locked => read/write queue is formed.

_Tests for Lock/Unlock (two ways: two threads, async call of two actions)._

	<system.web>
		<!-- Disable cookies for session -->
		<!--<sessionState cookieless="UseUri" />-->
		<!-- Using State Server: regedit HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services port 42424 -->
		<sessionState cookieless="UseCookies" mode="StateServer" stateConnectionString="tcpip=localhost:42424" />
	</system.web>