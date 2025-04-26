<HTML>
<HEAD>
<META NAME="Author" CONTENT="">
<META NAME="GENERATOR" CONTENT="G Development Environment">
</HEAD>
<BODY BGCOLOR="#FFFFFF">
<A NAME="Create.vi"></A><H2>Create.vi</H2>
<P>Creates a new image reference with the specified, unique name. This allocates memory to hold image data and returns a reference  for subsequent image processing operations.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/4e5d7a3a-053c-4f30-b313-89394091b9f4" ALT="Create.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
</TD>
<TD>
<B>Image Name</B> <P>A unique identifier assigned to the created image reference</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4ffa2912-cadf-4f0d-aa73-07d1d228cbc4" ALT="cenum"></P>
</TD>
<TD>
<B>Image Type</B> <P>Datatype of the pixel</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>Border</B> <P>Image borders are essential for kernel-based image processing. This surrounding layer of pixels provides the necessary neighborhood context for kernels to operate correctly, especially at image edges, ensuring accurate convolution results across the entire image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/fdd32e34-d40d-4ff0-a904-73d743b1005e" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="Dispose.vi"></A><H2>Dispose.vi</H2>
<P>Disposes of a previously generated image. This method releases the memory and resources associated with a specific image object, often identified internally (e.g., as a &quot;dellacote image&quot;), that is no longer required. </P>
<P><IMG SRC="https://github.com/user-attachments/assets/20b44b73-d6e4-4561-a23c-9f2debd8fe2c" ALT="Dispose.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
</TD>
<TD>
<B>Dispose All</B> <P>Releases all currently held image references</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<A NAME="Copy.vi"></A><H2>Copy.vi</H2>
<P>Creates an independent duplicate of an image, including its pixel data, dimensions, and metadata. Modifications to the copy do not affect the original.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/a9d878b5-6503-4dfe-b734-d489c8c7ceeb" ALT="Copy.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Src Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Dst Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/fdd32e34-d40d-4ff0-a904-73d743b1005e" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Dst Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="Cast.vi"></A><H2>Cast.vi</H2>
<P>Converts  the image's pixel data type. </P>
<P>For 8-bit and 16-bit images, the scaling method for this conversion is set by the specified &quot;Method&quot;.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/2cf78030-d78c-447a-9d5f-d2805b3ab99f" ALT="Cast.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Src Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Dst Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4ffa2912-cadf-4f0d-aa73-07d1d228cbc4" ALT="cenum"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/6761272f-47b7-4131-9d22-e5dae76702a7" ALT="cu32"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/89a7bdd4-d302-4b90-b9fb-fe3d78d3bc4d" ALT="c1dsgl"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/51e713ce-2a99-4a79-80b6-56572de7a94a" ALT="csgl"></P>
</TD>
<TD>
<B>Numeric</B> </TD>
</TR>
</Table>
</UL>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/fdd32e34-d40d-4ff0-a904-73d743b1005e" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Dst Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="WriteBitDepth.vi"></A><H2>WriteBitDepth.vi</H2>
<P>Sets number of bits per pixel, determining the range of representable colors or shades.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/d6db9086-78d7-4533-b01f-52557cc2850f" ALT="WriteBitDepth.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6761272f-47b7-4131-9d22-e5dae76702a7" ALT="cu32"></P>
</TD>
<TD>
<B>BitDepth</B> <P>The bit range of representable colors or shades.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/fdd32e34-d40d-4ff0-a904-73d743b1005e" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="ReadBitDepth.vi"></A><H2>ReadBitDepth.vi</H2>
<P>Retruns number of bits per pixel, determining the range of representable colors or shades.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/0808d836-4dda-4264-915a-5cbe4797ca7b" ALT="ReadBitDepth.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/fdd32e34-d40d-4ff0-a904-73d743b1005e" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/746c8c4e-1ae7-49e7-b0f0-3d19f955fac3" ALT="iu32"></P>
</TD>
<TD>
<B>BitDepth</B> <P>The bit range of representable colors or shades.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="WriteImageSize.vi"></A><H2>WriteImageSize.vi</H2>
<P>Returns the image dimensions in pixel.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/74ef1b99-c7f8-4438-a967-43265d495cbd" ALT="WriteImageSize.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>Width</B> <P>The number of pixels along the horizontal axis of the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>Height</B> <P>The number of pixels along the vertical axis of the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/fdd32e34-d40d-4ff0-a904-73d743b1005e" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="ReadImageSize.vi"></A><H2>ReadImageSize.vi</H2>
<P>Returns the image dimensions in pixel.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/06a642f4-8dc2-4c35-9bcb-b171a65cb295" ALT="ReadImageSize.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/fdd32e34-d40d-4ff0-a904-73d743b1005e" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>Width</B> <P>The number of pixels along the horizontal axis of the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>Height</B> <P>The number of pixels along the vertical axis of the image.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="ReadImageInfo.vi"></A><H2>ReadImageInfo.vi</H2>
<P>Retrun image information.</P>
<P><IMG SRC="(https://github.com/user-attachments/assets/4854189a-09fa-4fb2-b26f-8c3549f4ee7a" ALT="ReadImageInfo.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/fdd32e34-d40d-4ff0-a904-73d743b1005e" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>Width</B> <P>The number of pixels along the horizontal axis of the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>Height</B> <P>The number of pixels along the vertical axis of the image.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/0026c8c3-a019-483d-9d29-aa5fa50a8d53" ALT="ienum"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
</TD>
<TD>
<B>Image Name</B> <P>A unique identifier assigned to the created image reference</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="ImageTypeToIMAQ.vi"></A><H2>ImageTypeToIMAQ.vi</H2>
<P>Convert the OLV image format to the IMAQ image format</P>
<P><IMG SRC="https://github.com/user-attachments/assets/01327b0e-7b56-40a4-9c1e-888fbca58f7e" ALT="ImageTypeToIMAQ.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4ffa2912-cadf-4f0d-aa73-07d1d228cbc4" ALT="cenum"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/746c8c4e-1ae7-49e7-b0f0-3d19f955fac3" ALT="iu32"></P>
</TD>
<TD>
<B>IMAQ Image Type</B> <P><B>Image Type</B> specifies the image type.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="IMAQImageTypeToOVL.vi"></A><H2>IMAQImageTypeToOVL.vi</H2>
<P>Convert the OLV image format to the IMAQ image format</P>
<P><IMG SRC="https://github.com/user-attachments/assets/9f094ea2-61a9-4ef7-a707-6967b633669d" ALT="IMAQImageTypeToOVL.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/6761272f-47b7-4131-9d22-e5dae76702a7" ALT="cu32"></P>
</TD>
<TD>
<B>IMAQ Image Type</B> <P><B>Image Type</B> specifies the image type.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/0026c8c3-a019-483d-9d29-aa5fa50a8d53" ALT="ienum"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<A NAME="WriteCustomData.vi"></A><H2>WriteCustomData.vi</H2>
<P>Write the provided data with the specified key in the image's data. </P>
<P>If the key is new, it's added; otherwise, its existing value is updated.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/c755f6e0-4dfd-437f-9ce8-fc0af4b3de20" ALT="WriteCustomData.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
</TD>
<TD>
<B>Key</B> <P>The identifier associated with the data.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
</TD>
<TD>
<B>Data</B> <P>Data, you can use flatten to string to save any datatype.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/fdd32e34-d40d-4ff0-a904-73d743b1005e" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<HR>
<A NAME="ReadCustomData.vi"></A><H2>ReadCustomData.vi</H2>
<P>Reads the data associated with a specific custom key stored within the image's data.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/e0926a38-055c-48da-8254-fc3e74764847" ALT="ReadCustomData.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
</TD>
<TD>
<B>Key</B> <P>The identifier associated with the data.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/fdd32e34-d40d-4ff0-a904-73d743b1005e" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
</TD>
<TD>
<B>Data</B> </TD>
</TR>
</Table>
<HR>
<A NAME="ReadAllCustomKeys.vi"></A><H2>ReadAllCustomKeys.vi</H2>
<P>Returns a array of all custom custom data keys associated with the image.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/701209da-b6f7-4365-a436-aa01f68f5c90" ALT="ReadAllCustomKeys.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/fdd32e34-d40d-4ff0-a904-73d743b1005e" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/746c8c4e-1ae7-49e7-b0f0-3d19f955fac3" ALT="iu32"></P>
</TD>
<TD>
<B>NumberOfKeys</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/faa2f6d0-0dcc-4d77-abc5-2472b6dff700" ALT="i1dstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
</TD>
<TD>
<B>String</B> </TD>
</TR>
</Table>
</UL>
<HR>
<A NAME="RemoveCustomData.vi"></A><H2>RemoveCustomData.vi</H2>
<P>Removes the specified key and its associated data from the image.</P>
<P><IMG SRC="https://github.com/user-attachments/assets/9b9582b0-5a4b-4a45-91d8-097fb3eb2996" ALT="RemoveCustomData.vi"></P>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/d0f3e15a-e92d-479e-9df2-dec8d9ea198a" ALT="cerrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/81e4a335-2667-4af6-ba2c-94843514b800" ALT="cbool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/2828de59-578f-494b-9249-e619e1f0ba49" ALT="ci32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/0072be3f-cb7e-4cb5-af3f-3755a003b767" ALT="cudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference In</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/84a38eac-b5cf-4b7e-a059-f87d8008e621" ALT="cstr"></P>
</TD>
<TD>
<B>Key</B> <P>The identifier associated with the data.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/b0d661df-5057-46d9-8143-59474d325868" ALT="ierrcodeclst"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/461faafc-25cc-4795-b075-3e008292da2b" ALT="ibool"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/bc97100f-a32b-4fc7-b204-c44218e15ef7" ALT="ii32"></P>
</TD>
<TD>
<B>code</B> </TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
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
<P><IMG SRC="https://github.com/user-attachments/assets/fdd32e34-d40d-4ff0-a904-73d743b1005e" ALT="iudtagrefflat"></P>
</TD>
<TD>
<B>Image Reference Out</B> <P>An Image reference is a handle to the actual image data in memory. It's important to note that you are responsible for manually releasing (deallocating) the memory associated with this image reference when it's no longer needed to prevent memory leaks.</P>
</TD>
</TR>
</Table>
<Table>
<TR valign=TOP>
<TD>
<P><IMG SRC="https://github.com/user-attachments/assets/4dcb4a45-447f-4877-96f3-0d5f0f0b6ef2" ALT="istr"></P>
</TD>
<TD>
<B>Data</B> </TD>
</TR>
</Table>
</BODY>
</HTML>
