# 文件上传靶场通关笔记

> 环境：本地 `http://zuoye/` 授权练习环境。各关的具体校验以本地页面“查看源码”和实际响应为准。上传成功、文件可访问、服务器执行是三个不同结果，实验时分别记录。下文只使用无害标记验证执行，不包含命令执行型 WebShell。
>
> 图片说明：所有截图与本笔记放在同一文件夹（`uplaod`），引用格式为 `![名字](./图片名.png)`。原笔记误写成 `./uplaod/xxx.png`（多了一层不存在的子目录），导致图片全部不可见，现已修正。15-21 关暂无截图，先用文字占位，补图时按同样格式写入即可。

## Pass-01：前端 JavaScript 校验

本关在浏览器端用 JavaScript 检查文件名或扩展名。前端校验方便用户提示，但请求仍由用户控制，不能代替服务端校验。做法是先在浏览器禁用 JavaScript（或直接用 Burp 绕过前端），再用 Burp 观察表单请求与服务端响应，记录前端拦截和服务端是否仍接收请求的区别。

![1，禁用](assets/image-20261211-210907-e9fbc628.png)

![1地址](assets/image-20261211-210907-fb42d36a.png)

![1.3](assets/image-20261211-210907-9e6a5a47.png)

![1.wang](assets/image-20261211-210907-27eba6e2.png)

## Pass-02：MIME 类型检查

本关依据上传请求中的 `Content-Type` 判断文件类型。这个值由客户端提供，不能证明文件真实格式。用 Burp 对比文件内容、文件名和请求头，再记录服务器返回结果。

![2burp](assets/image-20261211-210907-fab4dd94.png)

## Pass-03：黑名单后缀

服务端拒绝一组已知脚本后缀。黑名单容易漏掉未列出的扩展名，也容易受大小写、解析规则和中间件配置影响。观察源码中的后缀判断和大小写处理，记录拒绝条件。

![3.上传](assets/image-20261211-210907-72e6973f.png)

![3.2](assets/image-20261211-210907-4296ce4f.png)

## Pass-04：扩展名黑名单与服务器配置文件

本关扩展黑名单覆盖多种脚本后缀，同时考察 Apache 配置对文件处理方式的影响。笔记中的 `.htaccess` 和图片文件实验说明，文件内容与服务器配置可能改变文件被解析的方式。

![4.2](assets/image-20261211-210907-c8401208.png)

![4.3](assets/image-20261211-210907-f2fddfee.png)

## Pass-05：上传目录与服务器端处理

原实验记录显示上传目录存在 `readme.php`。请结合本关源码和截图确认该文件的作用，以及服务器是否会自动加载上传目录中的配置文件。仅凭文件存在不能证明配置已生效。

![5.1](assets/image-20261211-210907-ddfd0d57.png)

![5.2](assets/image-20261211-210907-0c3ca396.png)

## Pass-06：大小写处理

本关检查脚本后缀时未统一转换大小写，容易导致检查规则和服务器解析规则不一致。记录源码是否调用大小写规范化函数，以及不同大小写输入的响应。防御：先统一规范化文件名，再按小写扩展名进行白名单校验。

![6.1](assets/image-20261211-210907-43ac85c2.png)

## Pass-07：文件名末尾字符处理

本关考察文件名末尾的点等字符。不同操作系统、文件系统和 Web 服务器可能对文件名做不同规范化，导致检查时看到的名称与保存或解析时的名称不一致。防御：拒绝异常文件名，统一规范化后再校验，并由服务端重命名。

![7.1](assets/image-20261211-210907-fc8fd3de.png)

## Pass-08：空格与文件名规范化

检查服务端是否去除文件名末尾空格，以及校验前后处理顺序。记录原始请求文件名、服务端最终保存名和访问结果。以本关源码确认具体过滤函数。

![8.1](assets/image-20261211-210907-c06622a5.png)

![8.11](assets/image-20261211-210907-d88074dd.png)

## Pass-09：Windows NTFS 数据流语法

本类关卡通常演示 Windows 文件名与 NTFS 数据流标记 `::$DATA` 的处理差异。关键是比较应用层校验后的名称和 Windows 实际保存的名称；仅修改扩展名不能证明漏洞成立。

![9.11](assets/image-20261211-210907-4d92320d.png)

## Pass-10：多重后缀与字符串过滤顺序

检查源码是否仅删除某个敏感子串，以及删除后是否再次校验最终扩展名。多重后缀和替换顺序可能让应用判断结果与 Web 服务器解析结果不同。

![10.11](assets/image-20261211-210907-3c0c34c9.png)

**防御**：不要通过简单字符串替换净化文件名；解析单一最终扩展名并使用严格白名单。

## Pass-11：黑名单匹配方式

本关继续检查后缀过滤逻辑，包括是否区分大小写、是否只匹配一次，以及保存时是否沿用原始文件名。用源码和 Burp 响应记录本关实际的检查条件。

![11.11](assets/image-20261211-210907-a8f1b3e3.png)

## Pass-12：GET 参数与空字节历史问题

原记录中的路径由 GET 参数 `save_path` 参与拼接。旧版 PHP/底层文件 API 曾存在空字节截断问题，但在现代 PHP 环境中通常已修复，不能把 `%00` 作为普遍有效方法。记录 PHP 版本、参数解码结果及服务端最终保存路径。

```php
$img_path = $_GET['save_path'] . '/' . $name;
```

![12.11](assets/image-20261211-210907-73e74d6b.png)

![12.12](assets/image-20261211-210907-44cf05bb.png)

![12.13](assets/image-20261211-210907-b1b131ab.png)

**防御**：保存目录由服务端固定，忽略客户端路径；拒绝空字节和路径分隔符。

## Pass-13：POST 参数与编码差异

本关路径参数来自 POST 请求。GET 与 POST 的解码和数据表示需要按请求格式分析，不能简单概括为“POST 不解码”。在 Burp 中确认请求的 Content-Type、原始字节和 PHP 收到的参数，再判断是否存在旧环境的空字节处理问题。

![13.11](assets/image-20261211-210907-8702029c.png)

![13.12](assets/image-20261211-210907-36617fb7.png)

![13.14](assets/image-20261211-210907-e066bbc9.png)

![联想截图](assets/image-20261211-210907-42f46faf.png)

![区别](assets/image-20261211-210907-3ddf718d.png)

## Pass-14：文件头检查与文件包含

本关不再看文件名后缀，而由 `getReailFileType()` 读取文件**前两个字节**判断真实类型：`fopen` 打开文件后 `fread($file, 2)`，用 `unpack("C2chars", $bin)` 转成整数查表——`255216` 为 jpg、`13780` 为 png、`7173` 为 gif，其余判为 `unknown` 拒绝。

```php
$bin = fread($file, 2);
$strInfo = @unpack("C2chars", $bin);
$typeCode = intval($strInfo['chars1'].$strInfo['chars2']);
...
$img_path = UPLOAD_PATH."/".rand(10, 99).date("YmdHis").".".$file_type;
```

检查只看文件头，保存路径由服务端用随机数和时间拼接，后缀也由内容决定，因此文件名和路径都无法直接控制。思路是**图片拼接（图片马）**：把一段 PHP 标记拼到真实图片数据的末尾，前两字节仍是真图片头，可以通过检查。这就是你实战时做的动作——在命令行用二进制拼接生成：

```cmd
copy 1.jpg/b + code.php/b webshell.jpg
```

`1.jpg` 是真图片，`code.php` 内容是 `<?php echo 'PASS14_OK'; ?>`，`/b` 表示按二进制拼接，生成的 `webshell.jpg` 开头是真图、末尾带标记。

但保存后是图片后缀，直接访问只会被当作图片显示，必须借助靶场根目录的 `include.php?file=upload/文件名` 把它当 PHP 包含，响应中出现 `PASS14_OK` 才证明代码真的执行了。页面任务要求 jpg、png、gif 三种后缀都上传成功。

![14代码](assets/image-20261211-210907-dddd4e06.png)

![14.12](assets/image-20261211-210907-99ad8a3d.png)

![14.13](assets/image-20261211-210907-8173a6b0.png)

![45.jpg](assets/image-20261211-210907-089a99cf.png)

![webshell.jpg](assets/image-20261211-210907-80dfe548.png)

实验记录：一是文件后缀由内容决定——把 PNG 改名为 `.jpg` 上传，服务端仍按 PNG 头存成 `.png`，所以要以 upload 目录里的实际文件名为准；二是大图片的二进制数据里可能偶然出现 `<?`，被 include 当作 PHP 起始标签而报语法错误，改用极小的 1×1 GIF 作载体可以避免。

**防御**：不要只用文件头判断类型，应对图片完整解码并重新编码；上传目录不解析脚本，并消除文件包含风险。

## Pass-15：getimagesize 图片信息检查

|                                                                                                                   |      |                                               |
| ----------------------------------------------------------------------------------------------------------------- | ---- | --------------------------------------------- |
| 本关的 `isImage()` 改用 `getimagesize()` 读取图片尺寸和类型，再用 `image_type_to_extension($info[2])` 得到扩展名，并用 `stripos` 在 \`.jpeg | .png | .gif\` 中匹配。相比只读两字节，它要求文件能被识别为合法图片，否则返回 false。 |

```php
$info = getimagesize($filename);
$ext = image_type_to_extension($info[2]);
if (stripos($types, $ext) >= 0) { return $ext; }
...
$img_path = UPLOAD_PATH."/".rand(10, 99).date("YmdHis").$res;意本关用的是 `getimagesize()`，不是 `exif_imagetype()`（后者是 Pass-16）。`getimagesize()` 只解析图片头部，不关心文件尾部的附加数据，因此图片马仍成立：真图片加尾部无害标记，通过检查后用 `include.php?file=upload/文件名` 引用，以响应中是否出现标记验证执行。三种图片后缀都要测试。
```

> 

**防御**：解码后重采样输出，阻断附加数据；上传目录禁用脚本解析。

## Pass-16：exif_imagetype 类型检查

本关 `isImage()` 用 `exif_imagetype()` 读取文件头判断图像类型，按 `IMAGETYPE_GIF/JPEG/PNG` 常量返回 gif/jpg/png，依赖 php_exif 扩展。

```php
$image_type = exif_imagetype($filename);
switch ($image_type) {
    case IMAGETYPE_GIF:  return "gif";
    case IMAGETYPE_JPEG: return "jpg";
    case IMAGETYPE_PNG:  return "png";
    default: return false;
}
$img_path = UPLOAD_PATH."/".rand(10, 99).date("YmdHis").".".$res;
```

它同样只看文件头部标识，不能证明文件内没有额外数据。保留合法图片头，尾部附加无害标记，上传后用靶场的文件包含页面引用并核对响应。若 `exif_imagetype()` 未定义，说明 php_exif 扩展未开启，应先记录环境再判断结果。



## Pass-17：图片二次渲染

本关是前面几关的防守升级，也是二次渲染的示范。它先按后缀和 MIME 白名单接收文件，再用 GD 库把图片解码并重新生成：

```php
$im = imagecreatefromjpeg($target_path);   // jpg / png / gif 各有对应函数
...
$newfilename = strval(rand()).".jpg";
imagejpeg($im, $img_path);
@unlink($target_path);                     // 删除原始上传文件
```

重新编码按像素重建文件，追加在图片末尾的 PHP 片段会丢失，所以前面那种简单图片马到这里会失效。要让代码在渲染后保留，必须把标记放在各格式渲染时不会被改写的区域（如 GIF 的注释块、PNG 的特定数据块），并对比上传前后的文件大小或内容，确认标记仍在。仍要通过 `include.php` 才能执行图片里的代码。

**防御**：二次渲染本身是有效手段，但要对 jpg/png/gif 分别验证，避免某些格式保留用户数据；重绘后的文件存入不可执行目录。

## Pass-18：条件竞争

本关的任务是上传 webshell，源码顺序是关键：先把上传文件保存到 upload 目录的**原始文件名**，之后才检查后缀白名单——合法则 rename，不合法则 unlink 删除。

```php
$upload_file = UPLOAD_PATH . '/' . $file_name;
if (move_uploaded_file($temp_file, $upload_file)) {   // 先落盘
    if (in_array($file_ext, $ext_arr)) {
        rename($upload_file, $img_path);              // 合法则改名
    } else {
        unlink($upload_file);                         // 非法则删除
    }
}
```

从“落盘”到“删除”之间存在一个很短的时间窗口，webshell 此时已经能被 Web 访问。用 Burp 的 Intruder 或并发脚本一边持续上传、一边持续访问该文件，抢在删除前命中，就能让代码执行。这是典型的条件竞争：检查与清理发生在文件已经可用之后。

> **防御**：先校验再落盘，校验通过后才移动到可访问目录；使用服务端生成的随机文件名，临时目录不对外暴露。

## Pass-19：上传类的后缀白名单与重命名

本关把上传逻辑交给 `myupload.php` 里的 `MyUpload` 类，依次执行 isUploadedFile → setDir → checkExtension → checkSize → move → renameFile。关键两处：

```php
// checkExtension()：取最后一个点之后的扩展名（带点），转小写后查白名单
if (!in_array(strtolower(strrchr($this->cls_filename, ".")), $this->cls_arr_ext_accepted)) ...

// renameFile()：新名用传入的 time() 数字，再拼回原扩展名
$extension = strrchr($this->cls_filename, ".");
$this->cls_file_rename_to .= $extension;
```

白名单包含 .jpg/.jpeg/.png/.gif 等常见图片与文档后缀，且会转小写，单纯改大小写或双后缀在这里过不去。绕过点在于命名与解析规则之间的差异：白名单校验的是“最后一个点之后”的扩展名，而服务器解析多点文件名、特殊字符的方式可能与应用层不一致，这类绕过强依赖 Apache/PHP 的具体版本配置，须以本地环境实测为准，不能照搬固定 payload。

**防御**：用 pathinfo 解析单一最终后缀并严格白名单，服务端完全重命名，禁止用户控制文件名和路径。

## Pass-20：黑名单过滤与可控保存名

本关由 `$_POST['save_name']` 决定保存文件名，只允许不在黑名单里的后缀。最值得注意的是那段被注释掉的净化代码：

```php
// $file_name = deldot($file_name);                      // 删除末尾的点 —— 被注释
// $file_ext = strtolower($file_ext);                    // 转小写 —— 被注释
// $file_ext = str_ireplace('::$DATA', '', $file_ext);   // 去数据流标记 —— 被注释
// $file_ext = trim($file_ext);                          // 去首尾空格 —— 被注释

$file_name = $_POST['save_name'];
$file_ext  = pathinfo($file_name, PATHINFO_EXTENSION);
if (!in_array($file_ext, $deny_ext)) {
    $img_path = UPLOAD_PATH . '/' . $file_name;          // 文件名用户可控
    move_uploaded_file($temp_file, $img_path);
}
```

黑名单里只有小写后缀，而 `in_array` 默认区分大小写，加上 deldot、strtolower、`::$DATA`、trim 四道规范化都被注释掉，于是大小写变体、末尾点、空格、NTFS 数据流等写法都可能让“检查时看到的后缀”和“实际落盘的解析结果”不一致。同时保存路径直接拼接用户输入的 `save_name`，文件名完全由客户端决定。



**防御**：恢复规范化（去点、去空、转小写、去 `::$DATA`），改用严格白名单，文件名由服务端随机生成且不接受客户端传入的保存名。

## Pass-21：MIME 白名单与数组参数绕过

本关是系列最后一关，做了两层检查：MIME 类型白名单，以及 `save_name` 的后缀白名单。

```php
$allow_type = array('image/jpeg','image/png','image/gif');
if (!in_array($_FILES['upload_file']['type'], $allow_type)) ...

$file = empty($_POST['save_name']) ? $_FILES['upload_file']['name'] : $_POST['save_name'];
if (!is_array($file)) { $file = explode('.', strtolower($file)); }
$ext = end($file);                                        // 取最后一段检查
if (!in_array($ext, $allow_suffix)) ...
$file_name = reset($file) . '.' . $file[count($file) - 1]; // 拼回保存名
```

漏洞在于 `$file` 允许是数组：检查阶段用 `end()` 只看最后一段是不是 jpg/png/gif，保存阶段却用 `reset()` 取第一段、`count($file)-1` 取倒数第二段来拼文件名。两段取自不同位置，就可以让检查看到合法后缀、落盘得到可执行后缀——例如构造不连续的数组下标，使 `count-1` 指向不存在的索引，末尾变成 `shell.php.`，Windows 保存时去掉末尾的点即为 `.php`。MIME 那一层可用 Burp 把 Content-Type 改成 `image/jpeg` 通过。

这关是对前面所有“检查与落盘不一致”问题的总结：检查用的值和保存用的值来自同一参数的不同部分，就留出了绕过空间。



**防御**：强制 `save_name` 为字符串并拒绝数组，解析唯一最终后缀做白名单校验，保存名完全由服务端生成。
