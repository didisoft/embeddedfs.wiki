<header class="entry-header page-header">

# Working with files

</header>

<div class="entry-content">

Files from an [Embedded file system](/embeddedfs/) are represented by the **EmFileInfo** class. The class provides an API very similar to the one available in [System.IO.FileInfo](https://docs.microsoft.com/en-us/dotnet/api/system.io.fileinfo). This article will illustrate how to work with **EmFileInfo**.

**EmFileInfo Core Members**

<table class="table table-hover">

<tbody>

<tr>

<td>[AppendText](#createtext)()</td>

<td>Creates a StreamWriter object that appends text to a file</td>

</tr>

<tr>

<td>[CopyToInternal](#copy)()</td>

<td>Copies an existing file to another file inside the [Embedded file system](/embeddedfs/)</td>

</tr>

<tr>

<td>[CopyToExternal](#copy)()</td>

<td>Copies an existing file to another file outside the [Embedded file system](/embeddedfs/)</td>

</tr>

<tr>

<td>[Create](#create)()</td>

<td>Creates a new file and returns a Stream object to iteract with the file</td>

</tr>

<tr>

<td>[Delete](#delete)()</td>

<td>Deletes the file</td>

</tr>

<tr>

<td>Directory</td>

<td>An instance of the parent [EmDirectoryInfo](/embeddedfs/examples/folder/)</td>

</tr>

<tr>

<td>Length</td>

<td>Gets the size of the current file</td>

</tr>

<tr>

<td>Name</td>

<td>Gets the name of the file</td>

</tr>

<tr>

<td>[Open](#open)()</td>

<td>Opens a file with various read/write parameters</td>

</tr>

<tr>

<td>[OpenRead](#open)()</td>

<td>Creates a read-only Stream for this file</td>

</tr>

<tr>

<td>[OpenText](#opentext)()</td>

<td>Creates a StreamReader that reads from this file</td>

</tr>

<tr>

<td>[OpenWrite](#open)()</td>

<td>Creates a write-only Stream for this file</td>

</tr>

</tbody>

</table>

<a name="create"></a>

## The EmFileInfo.Create() method

One way you can create a file handle is to use **EmFileInfo.Create()** like:

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System.IO</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System.Text</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">EmbeddedFS</span><span style="color: #008000;">;</span>

<span style="color: #6666cc; font-weight: bold;">class</span> Program
<span style="color: #008000;">{</span>
 <span style="color: #0600FF; font-weight: bold;">static</span> <span style="color: #6666cc; font-weight: bold;">void</span> Main<span style="color: #008000;">(</span><span style="color: #6666cc; font-weight: bold;">string</span><span style="color: #008000;">[</span><span style="color: #008000;">]</span> args<span style="color: #008000;">)</span>
 <span style="color: #008000;">{</span>
	EmDriveInfo drive <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #666666;">@"c:\File\drive.fs"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>

	EmFileInfo file <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmFileInfo<span style="color: #008000;">(</span>drive, <span style="color: #666666;">"myfile.txt"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
	<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008000;">(</span>Stream fs <span style="color: #008000;">=</span> fi<span style="color: #008000;">.</span><span style="color: #0000FF;">Create</span><span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">)</span>
	<span style="color: #008000;">{</span>
	 <span style="color: #6666cc; font-weight: bold;">Byte</span><span style="color: #008000;">[</span><span style="color: #008000;">]</span> info <span style="color: #008000;">=</span>
	 <span style="color: #008000;">new</span> UTF8Encoding<span style="color: #008000;">(</span><span style="color: #0600FF; font-weight: bold;">true</span><span style="color: #008000;">)</span><span style="color: #008000;">.</span><span style="color: #0000FF;">GetBytes</span><span style="color: #008000;">(</span><span style="color: #666666;">"This is some text in the file."</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>

	 <span style="color: #008080; font-style: italic;">//Add some information to the file.</span>
	 fs<span style="color: #008000;">.</span><span style="color: #0000FF;">Write</span><span style="color: #008000;">(</span>info, <span style="color: #FF0000;">0</span>, info<span style="color: #008000;">.</span><span style="color: #0000FF;">Length</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
	<span style="color: #008000;">}</span>
 <span style="color: #008000;">}</span>
<span style="color: #008000;">}</span></pre>

</td>

</tr>

</tbody>

</table>

using System; using System.IO; using System.Text; using EmbeddedFS; class Program { static void Main(string[] args) { EmDriveInfo drive = new EmDriveInfo(@"c:\File\drive.fs"); EmFileInfo file = new EmFileInfo(drive, "myfile.txt"); using (Stream fs = fi.Create()) { Byte[] info = new UTF8Encoding(true).GetBytes("This is some text in the file."); //Add some information to the file. fs.Write(info, 0, info.Length); } } }

</div>

The EmFileInfo.Create() method returns a **System.IO.Stream** object that exposes synchronous and asynchronous methods for writing to the file. After you finish with the Stream object you have to ensure to close it down to release the underlying handle to the embedded file system. You can use C# _using_ scope to allow the compiler to generate teardown logic.  
<a name="open"></a>

## EmFileInfo.OpenRead() and EmFileInfo.OpenWrite()

The EmFileInfo.OpenRead() and EmFileInfo.OpenWrite() methods return properly configured read-only and write-only System.IOStream instances.

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System.Text</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System.IO</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">EmbeddedFS</span><span style="color: #008000;">;</span>

<span style="color: #6666cc; font-weight: bold;">class</span> Program
<span style="color: #008000;">{</span>
 <span style="color: #0600FF; font-weight: bold;">static</span> <span style="color: #6666cc; font-weight: bold;">void</span> Main<span style="color: #008000;">(</span><span style="color: #6666cc; font-weight: bold;">string</span><span style="color: #008000;">[</span><span style="color: #008000;">]</span> args<span style="color: #008000;">)</span>
 <span style="color: #008000;">{</span>
	EmDriveInfo drive <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #666666;">@"c:\File\drive.fs"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>

	EmFileInfo file <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmFileInfo<span style="color: #008000;">(</span>drive, <span style="color: #666666;">"myfile.txt"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>

	<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008000;">(</span>Stream fs <span style="color: #008000;">=</span> file<span style="color: #008000;">.</span><span style="color: #0000FF;">OpenWrite</span><span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">)</span>
	<span style="color: #008000;">{</span>
	 <span style="color: #6666cc; font-weight: bold;">Byte</span><span style="color: #008000;">[</span><span style="color: #008000;">]</span> info <span style="color: #008000;">=</span>
	 <span style="color: #008000;">new</span> UTF8Encoding<span style="color: #008000;">(</span><span style="color: #0600FF; font-weight: bold;">true</span><span style="color: #008000;">)</span><span style="color: #008000;">.</span><span style="color: #0000FF;">GetBytes</span><span style="color: #008000;">(</span><span style="color: #666666;">"This is some text in the file."</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>

	 <span style="color: #008080; font-style: italic;">//Add some information to the file.</span>
	 fs<span style="color: #008000;">.</span><span style="color: #0000FF;">Write</span><span style="color: #008000;">(</span>info, <span style="color: #FF0000;">0</span>, info<span style="color: #008000;">.</span><span style="color: #0000FF;">Length</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
	<span style="color: #008000;">}</span>

	<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008000;">(</span>Stream fs <span style="color: #008000;">=</span> file<span style="color: #008000;">.</span><span style="color: #0000FF;">OpenRead</span><span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">)</span>
	<span style="color: #008000;">{</span>
	 <span style="color: #6666cc; font-weight: bold;">byte</span><span style="color: #008000;">[</span><span style="color: #008000;">]</span> b <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> <span style="color: #6666cc; font-weight: bold;">byte</span><span style="color: #008000;">[</span><span style="color: #FF0000;">1024</span><span style="color: #008000;">]</span><span style="color: #008000;">;</span>
	 UTF8Encoding temp <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> UTF8Encoding<span style="color: #008000;">(</span><span style="color: #0600FF; font-weight: bold;">true</span><span style="color: #008000;">)</span>
	 <span style="color: #0600FF; font-weight: bold;">while</span> <span style="color: #008000;">(</span>fs<span style="color: #008000;">.</span><span style="color: #0000FF;">Read</span><span style="color: #008000;">(</span>b,<span style="color: #FF0000;">0</span>,b<span style="color: #008000;">.</span><span style="color: #0000FF;">Length</span><span style="color: #008000;">)</span> <span style="color: #008000;">></span> <span style="color: #FF0000;">0</span><span style="color: #008000;">)</span>
	 <span style="color: #008000;">{</span>
	    Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span>temp<span style="color: #008000;">.</span><span style="color: #0000FF;">GetString</span><span style="color: #008000;">(</span>b<span style="color: #008000;">)</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
	 <span style="color: #008000;">}</span>
	<span style="color: #008000;">}</span>
 <span style="color: #008000;">}</span>
<span style="color: #008000;">}</span></pre>

</td>

</tr>

</tbody>

</table>

using System; using System.Text; using System.IO; using EmbeddedFS; class Program { static void Main(string[] args) { EmDriveInfo drive = new EmDriveInfo(@"c:\File\drive.fs"); EmFileInfo file = new EmFileInfo(drive, "myfile.txt"); using (Stream fs = file.OpenWrite()) { Byte[] info = new UTF8Encoding(true).GetBytes("This is some text in the file."); //Add some information to the file. fs.Write(info, 0, info.Length); } using (Stream fs = file.OpenRead()) { byte[] b = new byte[1024]; UTF8Encoding temp = new UTF8Encoding(true) while (fs.Read(b,0,b.Length) > 0) { Console.WriteLine(temp.GetString(b)); } } } }

</div>

<a name="opentext"></a>

## EmFileInfo.OpenText()

Another open centric member of the **EmFileInfo** type is **OpenText**(). Unline _Create_(), _OpenRead_() and _OpenWrite_(), which return a _Stream_ instance, **OpenText()** returns a **StreamReader**, suitabe for reading text data.

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System.IO</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">EmbeddedFS</span><span style="color: #008000;">;</span>

<span style="color: #6666cc; font-weight: bold;">class</span> Program
<span style="color: #008000;">{</span>
 <span style="color: #0600FF; font-weight: bold;">static</span> <span style="color: #6666cc; font-weight: bold;">void</span> Main<span style="color: #008000;">(</span><span style="color: #6666cc; font-weight: bold;">string</span><span style="color: #008000;">[</span><span style="color: #008000;">]</span> args<span style="color: #008000;">)</span>
 <span style="color: #008000;">{</span>
	EmDriveInfo drive <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #666666;">@"c:\File\drive.fs"</span>, <span style="color: #666666;">"drive password"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>

	EmFileInfo file <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmFileInfo<span style="color: #008000;">(</span>drive, <span style="color: #666666;">"myfile.txt"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
	<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008000;">(</span>StreamReader reader <span style="color: #008000;">=</span> fi<span style="color: #008000;">.</span><span style="color: #0000FF;">OpenText</span><span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">)</span>
	<span style="color: #008000;">{</span>
	 <span style="color: #6666cc; font-weight: bold;">string</span> s <span style="color: #008000;">=</span> <span style="color: #666666;">""</span><span style="color: #008000;">;</span>
	 <span style="color: #0600FF; font-weight: bold;">while</span> <span style="color: #008000;">(</span><span style="color: #008000;">(</span>s <span style="color: #008000;">=</span> reader<span style="color: #008000;">.</span><span style="color: #0000FF;">ReadLine</span><span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">)</span> <span style="color: #008000;">!=</span> <span style="color: #0600FF; font-weight: bold;">null</span><span style="color: #008000;">)</span>
	 <span style="color: #008000;">{</span>
	    Console<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span>s<span style="color: #008000;">)</span><span style="color: #008000;">;</span>
	 <span style="color: #008000;">}</span>
	<span style="color: #008000;">}</span>
 <span style="color: #008000;">}</span>
<span style="color: #008000;">}</span></pre>

</td>

</tr>

</tbody>

</table>

using System; using System.IO; using EmbeddedFS; class Program { static void Main(string[] args) { EmDriveInfo drive = new EmDriveInfo(@"c:\File\drive.fs", "drive password"); EmFileInfo file = new EmFileInfo(drive, "myfile.txt"); using (StreamReader reader = fi.OpenText()) { string s = ""; while ((s = reader.ReadLine()) != null) { Console.WriteLine(s); } } } }

</div>

<a name="createtext"></a>

## EmFileInfo.CreateText() and EmFileInfo.AppendText()

Both methods return a **StreamWriter** object as shown below. The difference is that **AppendText**() appends at the end of the file, whereas **CreateText**() overwrites the file contents.

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System.IO</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">EmbeddedFS</span><span style="color: #008000;">;</span>

<span style="color: #6666cc; font-weight: bold;">class</span> Program
<span style="color: #008000;">{</span>
 <span style="color: #0600FF; font-weight: bold;">static</span> <span style="color: #6666cc; font-weight: bold;">void</span> Main<span style="color: #008000;">(</span><span style="color: #6666cc; font-weight: bold;">string</span><span style="color: #008000;">[</span><span style="color: #008000;">]</span> args<span style="color: #008000;">)</span>
 <span style="color: #008000;">{</span>
	EmDriveInfo drive <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #666666;">@"c:\File\drive.fs"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>

	EmFileInfo file <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmFileInfo<span style="color: #008000;">(</span>drive, <span style="color: #666666;">"myfile.txt"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
	<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008000;">(</span>StreamWriter fs <span style="color: #008000;">=</span> file<span style="color: #008000;">.</span><span style="color: #0000FF;">CreateText</span><span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">)</span>
	<span style="color: #008000;">{</span>
	 fs<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span><span style="color: #666666;">"This is some text in the file."</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
	<span style="color: #008000;">}</span>

	<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008000;">(</span>StreamWriter fs <span style="color: #008000;">=</span> file<span style="color: #008000;">.</span><span style="color: #0000FF;">AppendText</span><span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">)</span>
	<span style="color: #008000;">{</span>
	 fs<span style="color: #008000;">.</span><span style="color: #0000FF;">WriteLine</span><span style="color: #008000;">(</span><span style="color: #666666;">"This is another text in the file."</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
	<span style="color: #008000;">}</span>
 <span style="color: #008000;">}</span>
<span style="color: #008000;">}</span></pre>

</td>

</tr>

</tbody>

</table>

using System; using System.IO; using EmbeddedFS; class Program { static void Main(string[] args) { EmDriveInfo drive = new EmDriveInfo(@"c:\File\drive.fs"); EmFileInfo file = new EmFileInfo(drive, "myfile.txt"); using (StreamWriter fs = file.CreateText()) { fs.WriteLine("This is some text in the file."); } using (StreamWriter fs = file.AppendText()) { fs.WriteLine("This is another text in the file."); } } }

</div>

<a name="delete"></a>

## Delete() method

The **Delete**() method removes a file. If the file doesn’t exist nothing will happen.

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System.IO</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">EmbeddedFS</span><span style="color: #008000;">;</span>

<span style="color: #6666cc; font-weight: bold;">class</span> Program
<span style="color: #008000;">{</span>
 <span style="color: #0600FF; font-weight: bold;">static</span> <span style="color: #6666cc; font-weight: bold;">void</span> Main<span style="color: #008000;">(</span><span style="color: #6666cc; font-weight: bold;">string</span><span style="color: #008000;">[</span><span style="color: #008000;">]</span> args<span style="color: #008000;">)</span>
 <span style="color: #008000;">{</span>
	EmDriveInfo drive <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #666666;">@"c:\File\drive.fs"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>

	EmFileInfo file <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmFileInfo<span style="color: #008000;">(</span>drive, <span style="color: #666666;">"myfile.txt"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
	file<span style="color: #008000;">.</span><span style="color: #0000FF;">Delete</span><span style="color: #008000;">(</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
 <span style="color: #008000;">}</span>
<span style="color: #008000;">}</span></pre>

</td>

</tr>

</tbody>

</table>

using System; using System.IO; using EmbeddedFS; class Program { static void Main(string[] args) { EmDriveInfo drive = new EmDriveInfo(@"c:\File\drive.fs"); EmFileInfo file = new EmFileInfo(drive, "myfile.txt"); file.Delete(); } }

</div>

<a name="copy"></a>

## Copying a file inside the embedded drive and outside of it.

A file can be copied with the method **EmFileInfo.CopyTo()** out of the embedded file system. And **EmFileInfo.CopyToInternal**() copies it in another location inside the embedded file system.

<div class="wp_syntax" style="position:relative;">

<table>

<tbody>

<tr>

<td class="code">

<pre class="csharp" style="font-family:monospace;"><span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">System.IO</span><span style="color: #008000;">;</span>
<span style="color: #0600FF; font-weight: bold;">using</span> <span style="color: #008080;">EmbeddedFS</span><span style="color: #008000;">;</span>

<span style="color: #6666cc; font-weight: bold;">class</span> Program
<span style="color: #008000;">{</span>
 <span style="color: #0600FF; font-weight: bold;">static</span> <span style="color: #6666cc; font-weight: bold;">void</span> Main<span style="color: #008000;">(</span><span style="color: #6666cc; font-weight: bold;">string</span><span style="color: #008000;">[</span><span style="color: #008000;">]</span> args<span style="color: #008000;">)</span>
 <span style="color: #008000;">{</span>
	EmDriveInfo drive <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmDriveInfo<span style="color: #008000;">(</span><span style="color: #666666;">@"c:\File\drive.fs"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>

        EmFileInfo file <span style="color: #008000;">=</span> <span style="color: #008000;">new</span> EmFileInfo<span style="color: #008000;">(</span>drive, <span style="color: #666666;">"myfile.txt"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
        <span style="color: #008080; font-style: italic;">// copy outside of the embedded file system</span>
        file<span style="color: #008000;">.</span><span style="color: #0000FF;">CopyTo</span><span style="color: #008000;">(</span><span style="color: #666666;">@"c:\Temp\afile.txt"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
        <span style="color: #008080; font-style: italic;">// copy inside the embedded file system</span>
        file<span style="color: #008000;">.</span><span style="color: #0000FF;">CopyToInternal</span><span style="color: #008000;">(</span><span style="color: #666666;">@"\Temp\afile.txt"</span><span style="color: #008000;">)</span><span style="color: #008000;">;</span>
 <span style="color: #008000;">}</span>
<span style="color: #008000;">}</span></pre>

</td>

</tr>

</tbody>

</table>

using System; using System.IO; using EmbeddedFS; class Program { static void Main(string[] args) { EmDriveInfo drive = new EmDriveInfo(@"c:\File\drive.fs"); EmFileInfo file = new EmFileInfo(drive, "myfile.txt"); // copy outside of the embedded file system file.CopyTo(@"c:\Temp\afile.txt"); // copy inside the embedded file system file.CopyToInternal(@"\Temp\afile.txt"); } }

</div>

</div>