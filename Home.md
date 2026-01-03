Welcome to the palmmicro_web_update wiki!

* 1.修改php/sql.php文件适配本地数据库
```
function SqlConnectDatabase()
{
	// 设置用户定义的错误处理函数
	error_reporting(E_ALL);
	set_error_handler('_errorHandler');

//	if (UrlGetIp() != '222.125.92.104')		die('Failed to connect to server');

	global $g_link;

	$g_link = mysqli_connect('127.0.0.1', 'root', '123456');	// Connect to mysql server
	if (!$g_link)		die('Failed to connect to server');

	// 使用utf8mb4字符集支持更广泛的字符
	mysqli_set_charset($g_link, 'utf8mb4');
	$db = mysqli_select_db($g_link, DB_DATABASE);		// Select database
	if (!$db)
	{
	    DebugString('No database yet, create it');
		SqlCreateDatabase(DB_DATABASE);
	}
}
```
* 2. 移除php/layout.php中，关于LayoutIsMobilePhone 手机布局相关

```
require_once('account.php');
require_once('menu.php');
require_once('copyright.php');
require_once('analytics.php');
require_once('adsense.php');
require_once('ui/echohtml.php');

// require_once('Mobile-Detect/standalone/autoloader.php');
// require_once('Mobile-Detect/src/MobileDetectStandalone.php');
use Detection\Exception\MobileDetectException;
use Detection\MobileDetectStandalone;

define('DEFAULT_WIDTH', 640);
define('DEFAULT_DISPLAY_WIDTH', 900);
define('LEFT_MENU_WIDTH', 30 + 120 + 30 + 50);										// 最左边菜单宽度 width=30, 120, 30, 50
define('MIN_SCRREN_WIDTH', DEFAULT_DISPLAY_WIDTH + 10 + DEFAULT_ADSENSE_WIDTH);		// 隔10个像素再显示最右边的广告, 见下面width=10

function LayoutIsMobilePhone()
{
// 	$detect = new MobileDetectStandalone();
// 	$detect->setUserAgent($_SERVER['HTTP_USER_AGENT'] ?? '');
// 	try
// 	{
// 		if ($detect->isMobile() && !$detect->isTablet())	return true;
// 	}
// 	catch (MobileDetectException $e)
// 	{
// 		DebugPrint($e);
// 	}
    return false;
}
```

* 3. 字符串编码问题，修改写入文件中编码问题，但是存入数据stock的字符串name还是有问题。

SELECT * FROM n5gl0n39mnyn183l_camman.stock;

```
function PrefetchSaveSinaData($strFileName, $strData)
{
//	DebugString(__FUNCTION__.$strFileName.' '.$strData, true);
	$strDataUtf8 = mb_convert_encoding($strData, 'UTF-8', 'GBK,GB2312,ASCII');
        file_put_contents($strFileName, $strDataUtf8);
// 	file_put_contents($strFileName, $strData);
}
```

* 4. 数据库表中字段为空的报错处理