<HTML>
<HEAD>
<META NAME="Author" CONTENT="">
<META NAME="GENERATOR" CONTENT="G Development Environment">
</HEAD>
<BODY BGCOLOR="#FFFFFF">
<A NAME="ReadImageFile.vi"></A><H2>ReadImageFile.vi</H2>
<P>Reads an image from a file (supporting BMP, TIFF, JPEG, JPEG2000, PNG) and can also read non-standard formats if the &quot;read raw file&quot; option is enabled.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/f53cdfc2-9ee1-414f-b57a-b4331d1649e2" ALT="ReadImageFile.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/47f08084-7a74-4cf4-b525-e8b37f4eb5c1" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/778de0e6-a681-4ca7-abaa-d7bc0a7a453f" ALT="cpath"></P>
</TD>
<TD>
<B>File Path</B> <P>Path to the image file</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Load Color Pallete</B> <P>Loads a color palette for remapping monochrome image colors. The palette assigns a display color to each grayscale value (index).</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Use File Path Image Type</B> <P>Extracts the file type from the provided path</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>ImageFileOptions</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d8febe69-b63e-4cef-9fc0-a6fbf866a9df" ALT="cu32"></P>
</TD>
<TD>
<B>File Data Type</B> <P> indicates how the image file is encoded.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>Offset to Data</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/5bd2434d-2caa-453a-8342-3eec6809f94f" ALT="cenum"></P>
</TD>
<TD>
<B>Use Min Max</B> <P>Specifies whether a user-defined minimum and maximum are being used.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/507c8799-ad51-4c97-9e32-ca0e249a4ce2" ALT="csgl"></P>
</TD>
<TD>
<B>Optional Min Value</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/507c8799-ad51-4c97-9e32-ca0e249a4ce2" ALT="csgl"></P>
</TD>
<TD>
<B>Optional Max Value</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/5bd2434d-2caa-453a-8342-3eec6809f94f" ALT="cenum"></P>
</TD>
<TD>
<B>Byte Order</B> <P>Byte Order (Endianness) defines how multi-byte pixel values are stored.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>Read Raw File</B> <P>Indicates a non-standard file format. If true, further options specify how to read the data.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d6860962-ee65-44a0-a7cc-3bd9f767866b" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/bdfce725-8fe0-43f0-bd5a-d58e4a86fd46" ALT="i1dnclst"></P>
</TD>
<TD>
<B>Color Palette</B> <P>The loaded color palette saved with the image.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b10cb834-a543-493b-9238-3cf00e5dc707" ALT="inclst"></P>
</TD>
<TD>
<B>ColorPaletteValue</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/c63cb7fc-f46c-406b-82e4-3be4060fd899" ALT="iu8"></P>
</TD>
<TD>
<B>Red</B> <P>Red pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/c63cb7fc-f46c-406b-82e4-3be4060fd899" ALT="iu8"></P>
</TD>
<TD>
<B>Green</B> <P>Green pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/c63cb7fc-f46c-406b-82e4-3be4060fd899" ALT="iu8"></P>
</TD>
<TD>
<B>Blue</B> <P>Blue pixel value</P>
</TD>
</TR>
</Table>
</UL>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>File Data Type</B> <P>Datatype of the loaded image</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>Pixel Size</B> <P>Pixel size from the file header.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="ReadImageFileInfo.vi"></A><H2>ReadImageFileInfo.vi</H2>
<P>Returns the information of an save image file</P>
<P><IMG SRC="https://github.com/user-attachments/assets/334afe35-0d20-4ad5-92cb-8e5473968bd1" ALT="ReadImageFileInfo.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/778de0e6-a681-4ca7-abaa-d7bc0a7a453f" ALT="cpath"></P>
</TD>
<TD>
<B>File Path</B> <P>Path to the image file</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>File Type</B> <P>Datatype of the loaded image</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>Width</B> <P>The number of pixels along the horizontal axis of the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>Height</B> <P>The number of pixels along the vertical axis of the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4de04518-7e7c-4806-b55e-8d4aa84dcbaf" ALT="ienum"></P>
</TD>
<TD>
<B>Image Type</B> <P>ImageFormat enum defines pixel data type: </P>
<P>MonoU8 (8-bit unsigned ), </P>
<P>MonoU16 (16-bit unsigned), </P>
<P>MonoI16 (16-bit signed), </P>
<P>MonoSGL (single-precision float), </P>
<P>ColorU32 (8x4 unsigned integer, RGBA), </P>
<P>ColorU64 (16x4 unsigned integer, RGBA).</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/220f10fa-4b9e-4e3a-ad20-dcc1ede7c668" ALT="iu32"></P>
</TD>
<TD>
<B>File Data Type</B> <P>Specifies the encoding method used in the image.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="ReadImageFileWithVisionInfo.vi"></A><H2>ReadImageFileWithVisionInfo.vi</H2>
<P>Reads an image and the vision info saved allong ( Overlays, custom data)</P>
<P><IMG SRC="https://github.com/user-attachments/assets/47d59d17-9470-4095-9db0-9638f6a6cec6" ALT="ReadImageFileWithVisionInfo.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/47f08084-7a74-4cf4-b525-e8b37f4eb5c1" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/778de0e6-a681-4ca7-abaa-d7bc0a7a453f" ALT="cpath"></P>
</TD>
<TD>
<B>File Path</B> <P>Path to the image file</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Load Color Pallete</B> <P>Loads a color palette for remapping monochrome image colors. The palette assigns a display color to each grayscale value (index).</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Use File Path Image Type</B> <P>Extracts the file type from the provided path</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d6860962-ee65-44a0-a7cc-3bd9f767866b" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/bdfce725-8fe0-43f0-bd5a-d58e4a86fd46" ALT="i1dnclst"></P>
</TD>
<TD>
<B>Color Palette</B> <P>The loaded color palette saved with the image.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b10cb834-a543-493b-9238-3cf00e5dc707" ALT="inclst"></P>
</TD>
<TD>
<B>ColorPaletteValue</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/c63cb7fc-f46c-406b-82e4-3be4060fd899" ALT="iu8"></P>
</TD>
<TD>
<B>Red</B> <P>Red pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/c63cb7fc-f46c-406b-82e4-3be4060fd899" ALT="iu8"></P>
</TD>
<TD>
<B>Green</B> <P>Green pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/c63cb7fc-f46c-406b-82e4-3be4060fd899" ALT="iu8"></P>
</TD>
<TD>
<B>Blue</B> <P>Blue pixel value</P>
</TD>
</TR>
</Table>
</UL>
</UL>
<HR>
<A NAME="WriteImageFile.vi"></A><H2>WriteImageFile.vi</H2>
<P>Saves the image to a file in the chosen format.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/99d30da0-fa08-4dd7-bad8-ebddb741be56" ALT="WriteImageFile.vi"></P>
<HR>
<A NAME="WriteImageFileBMP.vi"></A><H2>WriteImageFileBMP.vi</H2>
<P>Saves the image to a file in the chosen format.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/142b9ca9-8f63-4904-9e50-c0d822c02abe" ALT="WriteImageFileBMP.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/47f08084-7a74-4cf4-b525-e8b37f4eb5c1" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/fda50ddd-c940-4322-8ba9-659770e706ff" ALT="c1dnclst"></P>
</TD>
<TD>
<B>Color Palette</B> <P>The loaded color palette saved with the image.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>ColorPaletteValue</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Red</B> <P>Red pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Green</B> <P>Green pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Blue</B> <P>Blue pixel value</P>
</TD>
</TR>
</Table>
</UL>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/778de0e6-a681-4ca7-abaa-d7bc0a7a453f" ALT="cpath"></P>
</TD>
<TD>
<B>File Path</B> <P>Path to the image file</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Compress</B> <P>Specifies whether to apply compression when saving</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d6860962-ee65-44a0-a7cc-3bd9f767866b" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="WriteImageFilePNG.vi"></A><H2>WriteImageFilePNG.vi</H2>
<P>Saves the image to a file in the chosen format.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/c26c287a-8214-4d3b-a056-a41b50c49f45" ALT="WriteImageFilePNG.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/47f08084-7a74-4cf4-b525-e8b37f4eb5c1" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/fda50ddd-c940-4322-8ba9-659770e706ff" ALT="c1dnclst"></P>
</TD>
<TD>
<B>Color Palette</B> <P>The loaded color palette saved with the image.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>ColorPaletteValue</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Red</B> <P>Red pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Green</B> <P>Green pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Blue</B> <P>Blue pixel value</P>
</TD>
</TR>
</Table>
</UL>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/778de0e6-a681-4ca7-abaa-d7bc0a7a453f" ALT="cpath"></P>
</TD>
<TD>
<B>File Path</B> <P>Path to the image file</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Use bit depth</B> <P>Choose between bit depth-based or value-range-based conversion to unsigned format.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d8febe69-b63e-4cef-9fc0-a6fbf866a9df" ALT="cu32"></P>
</TD>
<TD>
<B>Image Quality</B> <P>The degree of compression applied to the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d6860962-ee65-44a0-a7cc-3bd9f767866b" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="WriteImageFilePngVisionInfo.vi"></A><H2>WriteImageFilePngVisionInfo.vi</H2>
<P>Saves the image to a file in the chosen format with extra vision information (overlays, keys)</P>
<P><IMG SRC="https://github.com/user-attachments/assets/7ca44548-8a43-4494-9005-3e77b2b98cd1" ALT="WriteImageFilePngVisionInfo.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/47f08084-7a74-4cf4-b525-e8b37f4eb5c1" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/fda50ddd-c940-4322-8ba9-659770e706ff" ALT="c1dnclst"></P>
</TD>
<TD>
<B>Color Palette</B> <P>The loaded color palette saved with the image.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>ColorPaletteValue</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Red</B> <P>Red pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Green</B> <P>Green pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Blue</B> <P>Blue pixel value</P>
</TD>
</TR>
</Table>
</UL>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/778de0e6-a681-4ca7-abaa-d7bc0a7a453f" ALT="cpath"></P>
</TD>
<TD>
<B>File Path</B> <P>Path to the image file</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Use bit depth</B> <P>Choose between bit depth-based or value-range-based conversion to unsigned format.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d8febe69-b63e-4cef-9fc0-a6fbf866a9df" ALT="cu32"></P>
</TD>
<TD>
<B>Image Quality</B> <P>The degree of compression applied to the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>


</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d6860962-ee65-44a0-a7cc-3bd9f767866b" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="WriteImageFileJpeg.vi"></A><H2>WriteImageFileJpeg.vi</H2>
<P>Saves the image to a file in the chosen format.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/3446dd91-cc68-4506-8789-7426929a4bfe" ALT="WriteImageFileJpeg.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/47f08084-7a74-4cf4-b525-e8b37f4eb5c1" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/fda50ddd-c940-4322-8ba9-659770e706ff" ALT="c1dnclst"></P>
</TD>
<TD>
<B>Color Palette</B> <P>The loaded color palette saved with the image.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>ColorPaletteValue</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Red</B> <P>Red pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Green</B> <P>Green pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Blue</B> <P>Blue pixel value</P>
</TD>
</TR>
</Table>
</UL>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/778de0e6-a681-4ca7-abaa-d7bc0a7a453f" ALT="cpath"></P>
</TD>
<TD>
<B>File Path</B> <P>Path to the image file</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d8febe69-b63e-4cef-9fc0-a6fbf866a9df" ALT="cu32"></P>
</TD>
<TD>
<B>Image Quality</B> <P>The degree of compression applied to the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d6860962-ee65-44a0-a7cc-3bd9f767866b" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="WriteImageFileJpeg2000.vi"></A><H2>WriteImageFileJpeg2000.vi</H2>
<P>Saves the image to a file in the chosen format.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/fcb6b101-d699-45c8-ad1b-aa048d0f1272" ALT="WriteImageFileJpeg2000.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/47f08084-7a74-4cf4-b525-e8b37f4eb5c1" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/fda50ddd-c940-4322-8ba9-659770e706ff" ALT="c1dnclst"></P>
</TD>
<TD>
<B>Color Palette</B> <P>The loaded color palette saved with the image.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>ColorPaletteValue</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Red</B> <P>Red pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Green</B> <P>Green pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Blue</B> <P>Blue pixel value</P>
</TD>
</TR>
</Table>
</UL>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/778de0e6-a681-4ca7-abaa-d7bc0a7a453f" ALT="cpath"></P>
</TD>
<TD>
<B>File Path</B> <P>Path to the image file</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Lossless</B> <P>Image will be saved without an compression</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/507c8799-ad51-4c97-9e32-ca0e249a4ce2" ALT="csgl"></P>
</TD>
<TD>
<B>Compression Ratio</B> <P>Percentage how much it will be compressed</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/45bfcde7-9f43-412e-a961-ee592bfb3332" ALT="ccclst"></P>
</TD>
<TD>
<B>Advanced Options</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/5bd2434d-2caa-453a-8342-3eec6809f94f" ALT="cenum"></P>
</TD>
<TD>
<B>Wavelet transform mode</B> <P>Specifies the wavelet transform algorithm used for file writing.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Use multi-component transform?</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>Max wavelet transform level</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/507c8799-ad51-4c97-9e32-ca0e249a4ce2" ALT="csgl"></P>
</TD>
<TD>
<B>Quantization step size</B> </TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d6860962-ee65-44a0-a7cc-3bd9f767866b" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="WriteImageFileTIFF.vi"></A><H2>WriteImageFileTIFF.vi</H2>
<P>Saves the image to a file in the chosen format.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/e1b538df-0c7f-41e4-a5ba-3c8c910ab36d" ALT="WriteImageFileTIFF.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/47f08084-7a74-4cf4-b525-e8b37f4eb5c1" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/fda50ddd-c940-4322-8ba9-659770e706ff" ALT="c1dnclst"></P>
</TD>
<TD>
<B>Color Palette</B> <P>The loaded color palette saved with the image.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>ColorPaletteValue</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Red</B> <P>Red pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Green</B> <P>Green pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Blue</B> <P>Blue pixel value</P>
</TD>
</TR>
</Table>
</UL>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/778de0e6-a681-4ca7-abaa-d7bc0a7a453f" ALT="cpath"></P>
</TD>
<TD>
<B>File Path</B> <P>Path to the image file</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>TIFF Options</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4d8d2e6e-e565-4c9b-88f8-694f8ce6d2b5" ALT="cdbl"></P>
</TD>
<TD>
<B>Rows Per Strip</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>Photometric</B> <P><B>Photometric</B> designates whether to interpret white or black as a zero value.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>Compression Type</B> <P><B>Compression Type</B> determines the compression type. By default, no compression is used.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d6860962-ee65-44a0-a7cc-3bd9f767866b" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="GetFileString.vi"></A><H2>GetFileString.vi</H2>
<P>Returns the entire image content encoded as a string representing an image file, suitable for saving or transferring over the network.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/e020b0b0-d4da-4903-acae-42fdb8fc7206" ALT="GetFileString.vi"></P>
<HR>
<A NAME="GetFileStringBmp.vi"></A><H2>GetFileStringBmp.vi</H2>
<P>Returns the entire image content encoded as a string representing an image file, suitable for saving or transferring over the network.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/3e307cba-4b3d-4897-8b9f-7dab77d58713" ALT="GetFileStringBmp.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/47f08084-7a74-4cf4-b525-e8b37f4eb5c1" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/fda50ddd-c940-4322-8ba9-659770e706ff" ALT="c1dnclst"></P>
</TD>
<TD>
<B>Color Palette</B> <P>The loaded color palette saved with the image.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>ColorPaletteValue</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Red</B> <P>Red pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Green</B> <P>Green pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Blue</B> <P>Blue pixel value</P>
</TD>
</TR>
</Table>
</UL>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Compress</B> <P>Specifies whether to apply compression when saving</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Base64 Encoded</B> <P>If TRUE, returns the entire image content as a Base64-encoded string.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d6860962-ee65-44a0-a7cc-3bd9f767866b" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>FileString</B> </TD>
</TR>
</Table>
<HR>
<A NAME="GetFileStringPng.vi"></A><H2>GetFileStringPng.vi</H2>
<P>Returns the entire image content encoded as a string representing an image file, suitable for saving or transferring over the network.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/59b9fac9-7de1-4430-825a-237d71bd6a01" ALT="GetFileStringPng.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/47f08084-7a74-4cf4-b525-e8b37f4eb5c1" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/fda50ddd-c940-4322-8ba9-659770e706ff" ALT="c1dnclst"></P>
</TD>
<TD>
<B>Color Palette</B> <P>The loaded color palette saved with the image.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>ColorPaletteValue</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Red</B> <P>Red pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Green</B> <P>Green pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Blue</B> <P>Blue pixel value</P>
</TD>
</TR>
</Table>
</UL>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Use bit depth</B> <P>Choose between bit depth-based or value-range-based conversion to unsigned format.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d8febe69-b63e-4cef-9fc0-a6fbf866a9df" ALT="cu32"></P>
</TD>
<TD>
<B>Image Quality</B> <P>The degree of compression applied to the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Base64 Encoded</B> <P>If TRUE, returns the entire image content as a Base64-encoded string.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d6860962-ee65-44a0-a7cc-3bd9f767866b" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>FileString</B> </TD>
</TR>
</Table>
<HR>
<A NAME="GetFileStringPngVisionInfo.vi"></A><H2>GetFileStringPngVisionInfo.vi</H2>
<P>Returns the entire image content encoded as a string representing an image file, suitable for saving or transferring over the network.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/7a4149fd-704b-449a-bc9e-d6e4d17ef768" ALT="GetFileStringPngVisionInfo.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/47f08084-7a74-4cf4-b525-e8b37f4eb5c1" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/fda50ddd-c940-4322-8ba9-659770e706ff" ALT="c1dnclst"></P>
</TD>
<TD>
<B>Color Palette</B> <P>The loaded color palette saved with the image.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>ColorPaletteValue</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Red</B> <P>Red pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Green</B> <P>Green pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Blue</B> <P>Blue pixel value</P>
</TD>
</TR>
</Table>
</UL>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Base64 Encoded</B> <P>If TRUE, returns the entire image content as a Base64-encoded string.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d6860962-ee65-44a0-a7cc-3bd9f767866b" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>FileString</B> </TD>
</TR>
</Table>
<HR>
<A NAME="GetFileStringJpeg.vi"></A><H2>GetFileStringJpeg.vi</H2>
<P>Returns the entire image content encoded as a string representing an image file, suitable for saving or transferring over the network.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/c44e5a1e-62c8-4bc7-9769-d7cef3df15f3" ALT="GetFileStringJpeg.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/47f08084-7a74-4cf4-b525-e8b37f4eb5c1" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/fda50ddd-c940-4322-8ba9-659770e706ff" ALT="c1dnclst"></P>
</TD>
<TD>
<B>Color Palette</B> <P>The loaded color palette saved with the image.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>ColorPaletteValue</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Red</B> <P>Red pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Green</B> <P>Green pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Blue</B> <P>Blue pixel value</P>
</TD>
</TR>
</Table>
</UL>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d8febe69-b63e-4cef-9fc0-a6fbf866a9df" ALT="cu32"></P>
</TD>
<TD>
<B>Image Quality</B> <P>The degree of compression applied to the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Base64 Encoded</B> <P>If TRUE, returns the entire image content as a Base64-encoded string.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d6860962-ee65-44a0-a7cc-3bd9f767866b" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>FileString</B> </TD>
</TR>
</Table>
<HR>
<A NAME="GetFileStringTiff.vi"></A><H2>GetFileStringTiff.vi</H2>
<P>Returns the entire image content encoded as a string representing an image file, suitable for saving or transferring over the network.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/8a08497b-a65a-4d29-8f99-8cf7ade949b1" ALT="GetFileStringTiff.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/93bd5727-fe92-40ad-800d-87a4d2a5f87e" ALT="cerrcodeclst"></P>
</TD>
<TD>
<B>error in</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4e8d19c1-630b-4d53-99c8-ae2eebaca880" ALT="cstr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/47f08084-7a74-4cf4-b525-e8b37f4eb5c1" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/fda50ddd-c940-4322-8ba9-659770e706ff" ALT="c1dnclst"></P>
</TD>
<TD>
<B>Color Palette</B> <P>The loaded color palette saved with the image.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>ColorPaletteValue</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Red</B> <P>Red pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Green</B> <P>Green pixel value</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d50776e5-e0a6-4faa-9bca-be2bfd7ae9d5" ALT="cu8"></P>
</TD>
<TD>
<B>Blue</B> <P>Blue pixel value</P>
</TD>
</TR>
</Table>
</UL>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/39562623-e3d7-42c1-89d1-17f5608e8848" ALT="cnclst"></P>
</TD>
<TD>
<B>TIFF Options</B> </TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4d8d2e6e-e565-4c9b-88f8-694f8ce6d2b5" ALT="cdbl"></P>
</TD>
<TD>
<B>Rows Per Strip</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>Photometric</B> <P><B>Photometric</B> designates whether to interpret white or black as a zero value.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/362e56e4-8a44-41b1-8042-ceac2d93a68f" ALT="ci32"></P>
</TD>
<TD>
<B>Compression Type</B> <P><B>Compression Type</B> determines the compression type. By default, no compression is used.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/79211875-2bf8-4774-9601-e38cd492f53d" ALT="cbool"></P>
</TD>
<TD>
<B>Base64 Encoded</B> <P>If TRUE, returns the entire image content as a Base64-encoded string.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4770f323-1041-487b-8c09-fe6c4257f037" ALT="ierrcodeclst"></P>
</TD>
<TD>
<B>error out</B> <P><B>error in</B> can accept error information wired from VIs previously called. Use this information to decide if any functionality should be bypassed in the event of errors from other VIs.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error. </P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/672ab3d4-2c9c-4683-b218-3be7ca86b715" ALT="ibool"></P>
</TD>
<TD>
<B>status</B> <P><B>status</B> is TRUE (X) if an error occurred or FALSE (checkmark) to indicate a warning or that no error occurred.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6c13d811-2a5d-4876-a3dd-1191c075d983" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d6860962-ee65-44a0-a7cc-3bd9f767866b" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/9b1cfdad-3dc6-47ee-8539-08883f9799c2" ALT="istr"></P>
</TD>
<TD>
<B>FileString</B> </TD>
</TR>
</Table>
</BODY>
</HTML>