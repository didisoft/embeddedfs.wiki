<header class="entry-header page-header">

# Working with folders

</header>

<div class="entry-content">

Working with folders in [EmbeddedFS](/embeddedfs/) is very similar to the API available in [System.IO.EmDirectory](https://docs.microsoft.com/en-us/dotnet/api/system.io.directory) and [System.IO.EmDirectoryInfo,](https://docs.microsoft.com/en-us/dotnet/api/system.io.directoryinfo) with the corresponding classes **EmDirectory** and **EmDirectoryInfo**.

**List of Examples**

*   [Directory path string](#path)
*   [Create directory](#create)
*   [Delete directory](#delete)
*   [List directory contents](#list)
*   [Move directory](#move)
*   [RootDirectory, Parent, Root, Drive](#parent)

<a name="path"></a>

### Directory path string

A directory path in an [embedded file system](/embeddedfs/examples/drive/) can be specified either using backslash “\” or with a common slash “/”. For example, these are both valid paths in the embedded file system:

“/data/2021/”  
“\data\2021\”

Internally EmbeddedFS will convert both the backslash “\” and the common slash “/” to [Path.DirectorySeparatorChar](https://docs.microsoft.com/en-us/dotnet/api/system.io.path.directoryseparatorchar).

We can safely use **Path.Combine**, to create directory paths like:

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #6666cc; font-weight: bold;">string</span> path <span style="color: #008000;">=</span> Path<span style="color: #008000;">.</span><span style="color: #0000FF;">Combine</span><span style="color: #008000;">(</span><span style="color: #666666;">"/data/xfiles"</span>, <span style="color: #666666;">"subfolder"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span></pre>

</td>

</tr>

</tbody>

</table>

string path = Path.Combine("/data/xfiles", "subfolder");

</div>

The **Root Directory name** is a String containing [Path.DirectorySeparatorChar](https://docs.microsoft.com/en-us/dotnet/api/system.io.path.directoryseparatorchar)  
<a name="create"></a>

### Create directory

A directory is created with the **Create()** method. A subfolder can be created with **CreateSubdirectory():**

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">EmbeddedFS</span><span style="color: #008000;">;</span>
<span style="color: #008000;">...</span>
<span style="color: #0000FF;">EmDriveInfo</span> drive2 <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
EmDirectoryInfo dir <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDirectoryInfo<span style="color: #008000;">(</span>drive2, <span style="color: #666666;">"/data/"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
dir<span style="color: #008000;">.</span><span style="color: #0000FF;">Create</span><span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
EmDirectoryInfo dir3 <span style="color: #008000;">=</span> dir<span style="color: #008000;">.</span><span style="color: #0000FF;">CreateSubdirectory</span><span style="color: #008000;">(</span><span style="color: #666666;">"subdir"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span></pre>

</td>

</tr>

</tbody>

</table>

using EmbeddedFS; ... EmDriveInfo drive2 = new EmDriveInfo(); EmDirectoryInfo dir = new EmDirectoryInfo(drive2, "/data/"); dir.Create(); EmDirectoryInfo dir3 = dir.CreateSubdirectory("subdir");

</div>

<a name="delete"></a>

### Delete directory

An empty directory can be deleted with the **Delete()** method. If the directory has any contents an [IOException](https://docs.microsoft.com/en-us/dotnet/api/system.io.ioexception) will be thrown.

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;">EmDriveInfo drive2 <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #666666;">"c:<span style="color: #008080; font-weight: bold;">\T</span>emp<span style="color: #008080; font-weight: bold;">\m</span>ydrive.fs"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
EmDirectoryInfo dir <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDirectoryInfo<span style="color: #008000;">(</span>drive2, <span style="color: #666666;">"/data/"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">if</span> <span style="color: #008000;">(</span>dir<span style="color: #008000;">.</span><span style="color: #0000FF;">Exists</span><span style="color: #008000;">)</span>
<span style="color: #008000;">{</span>
  dir<span style="color: #008000;">.</span><span style="color: #0000FF;">Delete</span><span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
<span style="color: #008000;">}</span></pre>

</td>

</tr>

</tbody>

</table>

EmDriveInfo drive2 = new EmDriveInfo("c:\Temp\mydrive.fs"); EmDirectoryInfo dir = new EmDirectoryInfo(drive2, "/data/"); if (dir.Exists) { dir.Delete(); }

</div>

It is important to remember that the root directory cannot be deleted.  
<a name="list"></a>

### List directory contents

A directory contains other directories (**EmDirectoryInfo** objects) or files (**EmFileInfo** objects).  
We can list the directory contents with either **GetFiles**() and **GertDirectories**() or with **EnumerateFiles**() and **EnumerateDirectories**()

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;">EmDriveInfo drive2 <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #666666;">"c:<span style="color: #008080; font-weight: bold;">\T</span>emp<span style="color: #008080; font-weight: bold;">\m</span>ydrive.fs"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
EmDirectoryInfo dir <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDirectoryInfo<span style="color: #008000;">(</span>drive2, <span style="color: #666666;">"/data/"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">foreach</span> <span style="color: #008000;">(</span>EmFileInfo file <span style="color: #0600FF; font-weight: bold;">in</span> dir<span style="color: #008000;">.</span><span style="color: #0000FF;">GetFiles</span><span style="color: #008000;">(</span><span style="color: #666666;">"*.txt"</span><span style="color: #008000;">)</span><span style="color: #008000;">)</span>
<span style="color: #008000;">{</span>
  Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span>file<span style="color: #008000;">.</span><span style="color: #0000FF;">FullName</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
<span style="color: #008000;">}</span>

<span style="color: #0600FF; font-weight: bold;">foreach</span> <span style="color: #008000;">(</span>EmDirectoryInfo d <span style="color: #0600FF; font-weight: bold;">in</span> dir<span style="color: #008000;">.</span><span style="color: #0000FF;">GetDirectories</span><span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">)</span>
<span style="color: #008000;">{</span>
  Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span>d<span style="color: #008000;">.</span><span style="color: #0000FF;">FullName</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
<span style="color: #008000;">}</span></pre>

</td>

</tr>

</tbody>

</table>

EmDriveInfo drive2 = new EmDriveInfo("c:\Temp\mydrive.fs"); EmDirectoryInfo dir = new EmDirectoryInfo(drive2, "/data/"); foreach (EmFileInfo file in dir.GetFiles("*.txt")) { Console.WriteLine(file.FullName); } foreach (EmDirectoryInfo d in dir.GetDirectories()) { Console.WriteLine(d.FullName); }

</div>

<a name="move"></a>

### Moving a directory

In order to move a directory into another location, we have to ensure that the target directory exists.

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">EmbeddedFS</span><span style="color: #008000;">;</span>
<span style="color: #008000;">...</span>
<span style="color: #0000FF;">EmDriveInfo</span> drive2 <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
EmDirectoryInfo dir2 <span style="color: #008000;">=</span> drive2<span style="color: #008000;">.</span><span style="color: #0000FF;">RootDirectory</span><span style="color: #008000;">;</span>

EmDirectoryInfo dir <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDirectoryInfo<span style="color: #008000;">(</span>drive2, <span style="color: #666666;">"/data/"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
dir<span style="color: #008000;">.</span><span style="color: #0000FF;">Create</span><span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>

dir<span style="color: #008000;">.</span><span style="color: #0000FF;">MoveTo</span><span style="color: #008000;">(</span><span style="color: #666666;">"/data2/x1"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span></pre>

</td>

</tr>

</tbody>

</table>

using EmbeddedFS; ... EmDriveInfo drive2 = new EmDriveInfo(); EmDirectoryInfo dir2 = drive2.RootDirectory; EmDirectoryInfo dir = new EmDirectoryInfo(drive2, "/data/"); dir.Create(); dir.MoveTo("/data2/x1");

</div>

<a name="parent"></a>

### Parent, Root, Drive properties

An **EmDirectoryInfo** instance contains a few properties that link to its parent folder and the [EmDriveInfo](/embeddedfs/examples/drive/) instance where it belongs to. Here is how to get those properties:

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">EmbeddedFS</span><span style="color: #008000;">;</span>
<span style="color: #008000;">...</span>
<span style="color: #0000FF;">EmDriveInfo</span> drive <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
EmDirectoryInfo root <span style="color: #008000;">=</span> drive<span style="color: #008000;">.</span><span style="color: #0000FF;">RootDirectory</span><span style="color: #008000;">;</span>

EmDirectoryInfo dir <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDirectoryInfo<span style="color: #008000;">(</span>drive2, <span style="color: #666666;">"/data/"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
EmDirectoryInfo parent <span style="color: #008000;">=</span> dir<span style="color: #008000;">.</span><span style="color: #0000FF;">Parent</span><span style="color: #008000;">;</span>
EmDirectoryInfo root2 <span style="color: #008000;">=</span> dir<span style="color: #008000;">.</span><span style="color: #0000FF;">Root</span><span style="color: #008000;">;</span>
EmDriveInfo drive2 <span style="color: #008000;">=</span> dir<span style="color: #008000;">.</span><span style="color: #0000FF;">Drive</span><span style="color: #008000;">;</span></pre>

</td>

</tr>

</tbody>

</table>

using EmbeddedFS; ... EmDriveInfo drive = new EmDriveInfo(); EmDirectoryInfo root = drive.RootDirectory; EmDirectoryInfo dir = new EmDirectoryInfo(drive2, "/data/"); EmDirectoryInfo parent = dir.Parent; EmDirectoryInfo root2 = dir.Root; EmDriveInfo drive2 = dir.Drive;

</div>

</div>