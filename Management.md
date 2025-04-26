<HTML>
<HEAD>
<META NAME="Author" CONTENT="">
<META NAME="GENERATOR" CONTENT="G Development Environment">
</HEAD>
<BODY BGCOLOR="#FFFFFF">
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:Create.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:Create.vi</H2>
<P>Creates a new image reference with the specified, unique name. This allocates memory to hold image data and returns a reference  for subsequent image processing operations.</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_Createc.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:Create.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
</TD>
<TD>
<B>Image Name</B> <P>A unique identifier assigned to the created image reference</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/05d9c66f-1eef-4069-a6ca-453150029222" ALT="cenum"></P>
</TD>
<TD>
<B>Image Type</B> <P>Datatype of the pixel</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>Border</B> <P>Image borders are essential for kernel-based image processing. This surrounding layer of pixels provides the necessary neighborhood context for kernels to operate correctly, especially at image edges, ensuring accurate convolution results across the entire image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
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
<P><IMG SRC="iudtagrefflat.png" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:Dispose.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:Dispose.vi</H2>
<P>Disposes of a previously generated image. This method releases the memory and resources associated with a specific image object, often identified internally (e.g., as a &quot;dellacote image&quot;), that is no longer required. </P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_Disposec.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:Dispose.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
</TD>
<TD>
<B>Dispose All</B> <P>Releases all currently held image references</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:Copy.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:Copy.vi</H2>
<P>Creates an independent duplicate of an image, including its pixel data, dimensions, and metadata. Modifications to the copy do not affect the original.</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_Copyc.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:Copy.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Src Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Dst Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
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
<P><IMG SRC="iudtagrefflat.png" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Dst Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:Cast.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:Cast.vi</H2>
<P>Converts  the image's pixel data type. </P>
<P>For 8-bit and 16-bit images, the scaling method for this conversion is set by the specified &quot;Method&quot;.</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_Castc.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:Cast.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Src Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Dst Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/05d9c66f-1eef-4069-a6ca-453150029222" ALT="cenum"></P>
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
<P><IMG SRC="cu32.png" ALT="cu32"></P>
</TD>
<TD>
<B>Method</B> <P>This is valid only for 16-bit to 8-bit conversions.</P>
<P>Specifies the casting approach when changing pixel data types</P>
<P></P>
<P>- Use Bit Depth (0): Casts based on the image's bit depth information. </P>
<P>- Shift (1): Casts by right-shifting the pixel values by a specified &quot;Number of Shifts&quot;.</P>
<P>- Use Lookup Table (2): Casts using a provided &quot;Lookup Table&quot;. </P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>Number of Shifts</B> <P>For 16-bit to 8-bit conversions.</P>
<P>This specifies the number of bits to right-shift the pixel values during casting.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="c1dsgl.png" ALT="c1dsgl"></P>
</TD>
<TD>
<B>Lookup Table</B> <P>Array where the index is the original value, and the values at that indexs are the new values.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="csgl.png" ALT="csgl"></P>
</TD>
<TD>
<B>Numeric</B> </TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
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
<P><IMG SRC="iudtagrefflat.png" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Dst Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:WriteBitDepth.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:WriteBitDepth.vi</H2>
<P>Sets number of bits per pixel, determining the range of representable colors or shades.</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_WriteBitDepthc.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:WriteBitDepth.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="cu32.png" ALT="cu32"></P>
</TD>
<TD>
<B>BitDepth</B> <P>The bit range of representable colors or shades.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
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
<P><IMG SRC="iudtagrefflat.png" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:ReadBitDepth.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:ReadBitDepth.vi</H2>
<P>Retruns number of bits per pixel, determining the range of representable colors or shades.</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_ReadBitDepthc.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:ReadBitDepth.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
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
<P><IMG SRC="iudtagrefflat.png" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="iu32.png" ALT="iu32"></P>
</TD>
<TD>
<B>BitDepth</B> <P>The bit range of representable colors or shades.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:WriteImageSize.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:WriteImageSize.vi</H2>
<P>Returns the image dimensions in pixel.</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_WriteImageSizec.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:WriteImageSize.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>Width</B> <P>The number of pixels along the horizontal axis of the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>Height</B> <P>The number of pixels along the vertical axis of the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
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
<P><IMG SRC="iudtagrefflat.png" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:ReadImageSize.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:ReadImageSize.vi</H2>
<P>Returns the image dimensions in pixel.</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_ReadImageSizec.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:ReadImageSize.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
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
<P><IMG SRC="iudtagrefflat.png" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>Width</B> <P>The number of pixels along the horizontal axis of the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>Height</B> <P>The number of pixels along the vertical axis of the image.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:ReadImageInfo.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:ReadImageInfo.vi</H2>
<P>Retrun image information.</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_ReadImageInfoc.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:ReadImageInfo.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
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
<P><IMG SRC="iudtagrefflat.png" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>Width</B> <P>The number of pixels along the horizontal axis of the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>Height</B> <P>The number of pixels along the vertical axis of the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ienum.png" ALT="ienum"></P>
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
<P><IMG SRC="istr.png" ALT="istr"></P>
</TD>
<TD>
<B>Image Name</B> <P>A unique identifier assigned to the created image reference</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:ImageTypeToIMAQ.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:ImageTypeToIMAQ.vi</H2>
<P>Convert the OLV image format to the IMAQ image format</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_ImageTypeToIMAQc.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:ImageTypeToIMAQ.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/05d9c66f-1eef-4069-a6ca-453150029222" ALT="cenum"></P>
</TD>
<TD>
<B>OLV Image Type</B> <P>ImageFormat enum defines pixel data type: </P>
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
<P><IMG SRC="iu32.png" ALT="iu32"></P>
</TD>
<TD>
<B>IMAQ Image Type</B> <P><B>Image Type</B> specifies the image type.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:IMAQImageTypeToOVL.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:IMAQImageTypeToOVL.vi</H2>
<P>Convert the OLV image format to the IMAQ image format</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_IMAQImageTypeToOVLc.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:IMAQImageTypeToOVL.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="cu32.png" ALT="cu32"></P>
</TD>
<TD>
<B>IMAQ Image Type</B> <P><B>Image Type</B> specifies the image type.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="ienum.png" ALT="ienum"></P>
</TD>
<TD>
<B>OLV Image Type</B> <P>ImageFormat enum defines pixel data type: </P>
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
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
</TD>
<TD>
<B>source</B> <P><B>source</B> describes the origin of the error or warning.</P>
<P></P>
<P>Right-click the <B>error in</B> control on the front panel and select <B>Explain Error</B> or <B>Explain Warning</B> from the shortcut menu for more information about the error.</P>
</TD>
</TR>
</Table>
</UL>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:WriteCustomData.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:WriteCustomData.vi</H2>
<P>Write the provided data with the specified key in the image's data. </P>
<P>If the key is new, it's added; otherwise, its existing value is updated.</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_WriteCustomDatac.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:WriteCustomData.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
</TD>
<TD>
<B>Key</B> <P>The identifier associated with the data.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
</TD>
<TD>
<B>Data</B> <P>Data, you can use flatten to string to save any datatype.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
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
<P><IMG SRC="iudtagrefflat.png" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:ReadCustomData.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:ReadCustomData.vi</H2>
<P>Reads the data associated with a specific custom key stored within the image's data.</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_ReadCustomDatac.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:ReadCustomData.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
</TD>
<TD>
<B>Key</B> <P>The identifier associated with the data.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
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
<P><IMG SRC="iudtagrefflat.png" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
</TD>
<TD>
<B>Data</B> </TD>
</TR>
</Table>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:ReadAllCustomKeys.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:ReadAllCustomKeys.vi</H2>
<P>Returns a array of all custom custom data keys associated with the image.</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_ReadAllCustomKeysc.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:ReadAllCustomKeys.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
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
<P><IMG SRC="iudtagrefflat.png" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="iu32.png" ALT="iu32"></P>
</TD>
<TD>
<B>NumberOfKeys</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="i1dstr.png" ALT="i1dstr"></P>
</TD>
<TD>
<B>Keys</B> <P>The identifier associated with the data.</P>
</TD>
</TR>
</Table>
<UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
</TD>
<TD>
<B>String</B> </TD>
</TR>
</Table>
</UL>
<HR>
<A NAME="OpenLvVision_Image.lvlib:Management.lvlib:RemoveCustomData.vi"></A><H2>OpenLvVision_Image.lvlib:Management.lvlib:RemoveCustomData.vi</H2>
<P>Removes the specified key and its associated data from the image.</P>
<P><IMG SRC="OpenLvVision_Image.lvlib_Management.lvlib_RemoveCustomDatac.png" ALT="OpenLvVision_Image.lvlib:Management.lvlib:RemoveCustomData.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/29c25b91-7c92-4aa1-8c7e-b9e61b1e84e2" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/12205308-27f0-4cd2-936f-db5a8b190330" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/3d2c108b-8fd9-4834-bfb4-9142a681c912" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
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
<P><IMG SRC="cudtagrefflat.png" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/67ac2589-cb7f-482d-ac4d-5c871636be71" ALT="cstr"></P>
</TD>
<TD>
<B>Key</B> <P>The identifier associated with the data.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="ierrcodeclst.png" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="ibool.png" ALT="ibool"></P>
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
<P><IMG SRC="ii32.png" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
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
<P><IMG SRC="iudtagrefflat.png" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="istr.png" ALT="istr"></P>
</TD>
<TD>
<B>Data</B> </TD>
</TR>
</Table>
</BODY>
</HTML>
