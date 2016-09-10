'====================================Eyetracker Code=========================================================

' For each new piece of user defined data that you add you must perform the following steps.
'	1. Add a new member to the end of the UserEyeGazeData data structure defined below.
'	2. Edit the script in the UserWriteUserEyeGazeData subroutine to append a tab character and
' new column label to the section that writes out the column labels.
'	3. Edit the script in the UserWriteUserEyeGazeData subroutine to append a tab character and
' the current value of the new variable.
'
'	Type UserEyeGazeData data structure is used to keep track of information specific to E-Prime conditional
' data per eye gaze observation.  You may use it to help you to track and log any additional
' experiment related data that you need to associate with the gaze data.
Type UserEyeGazeData
	TrialId as String
	TrialPhase as String

	' 1. Declare additional User Defined values here as needed
End Type


' Write a line of tab delimited data to the user defined gaze data file.
Sub UserWriteGazeDataFile(C as Context, theGazeData as TobiiEyeTrackerResponseData, theUserEyeGazeData as UserEyeGazeData )
	
	Dim strOut as String

	' Need to have a valid data structure.
	Debug.Assert Not theGazeData Is Nothing
	
	' If this is the first call to the file since it was opened then write
	' the column headers
	If TET_GetGazeDataFileLineNumber() = 0 Then
		
		' Common prefix
		strOut = "Subject" & ebTab & "Session" & ebTab & "ID" &	ebTab & "TETTime"

		' Append standard data from TET
		strOut = strOut & _
			ebTab & "RTTime" & ebTab & "CursorX" & ebTab & "CursorY" & ebTab & "TimestampSec" & ebTab & "TimestampMicrosec" & _
			ebTab & "XGazePosLeftEye"  & ebTab & "YGazePosLeftEye"  & ebTab & "XCameraPosLeftEye"  & ebTab & "YCameraPosLeftEye"  & ebTab & "DiameterPupilLeftEye"  & ebTab & "DistanceLeftEye"  & ebTab & "ValidityLeftEye" & _
			ebTab & "XGazePosRightEye" & ebTab & "YGazePosRightEye" & ebTab & "XCameraPosRightEye" & ebTab & "YCameraPosRightEye" & ebTab & "DiameterPupilRightEye" & ebTab & "DistanceRightEye" & ebTab & "ValidityRightEye"

		' Append additional user defined data
		strOut = strOut &_
			ebTab & "TrialID" &_
			ebTab & "TrialPhase"

			' 2. Declare additional column labels for User Defined columns here as needed
	
		' Write the line to the file
		TET_WriteGazeDataFile c, strOut
	End If

	' Write the new line of data values to the file

	' Common prefix
	strOut = c.GetAttrib( "Subject" ) & ebTab & c.GetAttrib( "Session" ) & ebTab & TET_GetGazeDataFileLineNumber() & ebTab & Format$( TET_ConvertToMilliseconds( theGazeData.TimestampSec, theGazeData.TimestampMicrosec ), "0.###" )

	' Append standard data from TET
	strOut = strOut & _
		ebTab & theGazeData.RTTime & ebTab & theGazeData.CursorX & ebTab & theGazeData.CursorY & ebTab & theGazeData.TimestampSec & ebTab & theGazeData.TimestampMicrosec & _
		ebTab & theGazeData.XGazePosLeftEye  & ebTab & theGazeData.YGazePosLeftEye  & ebTab & theGazeData.XCameraPosLeftEye  & ebTab & theGazeData.YCameraPosLeftEye &  ebTab & theGazeData.DiameterPupilLeftEye & 	ebTab & theGazeData.DistanceLeftEye  & ebTab & theGazeData.ValidityLeftEye & _
		ebTab & theGazeData.XGazePosRightEye & ebTab & theGazeData.YGazePosRightEye & ebTab & theGazeData.XCameraPosRightEye & ebTab & theGazeData.YCameraPosRightEye & ebTab & theGazeData.DiameterPupilRightEye & ebTab & theGazeData.DistanceRightEye & ebTab & theGazeData.ValidityRightEye

	' Append additional user defined data
	' NOTE: User defined columns may be empty if there was not a valid observation 
	strOut = strOut & _
		ebTab & theUserEyeGazeData.TrialId &_
		ebTab & theUserEyeGazeData.TrialPhase

		' 3. Declare additional User Defined values here as needed

	' Write the line to the file
	TET_WriteGazeDataFile c, strOut

End Sub


'======================================Start of General Eprime Subs===============================================

Sub SaveListToFile(ByRef lBlock as List, ByVal sFilePath as String, ByVal nStart as Integer, _
					ByVal nEnd as Integer, ByRef sAttributes() as String)

	Dim nAttributeLoop as Integer	
	Dim nLevelLoop as Integer
	Dim sTempString as String
	Dim sCompareHeader as String	

	sTempString = ""

	' If file already exist, do not write headers
	If FileExists(sFilePath) Then
		
		Open sFilePath For Append As #7

	' If file does not yet exist, write headers
	Else
		
		Open sFilePath For Output As #7

		' Write header
		For nAttributeLoop = 1 to Ubound(sAttributes)
		
			 sTempString = sTempString + sAttributes(nAttributeLoop)
		 
			 If not nAttributeLoop = Ubound(sAttributes) Then
				sTempString = sTempString + ebTab

			 End If

		Next nAttributeLoop
		
		Print #7, sTempString

	End If
	
	' Write data
	For nLevelLoop = nStart to nEnd
		
		sTempString = ""

		For nAttributeLoop = 1 to Ubound(sAttributes)
			
			sTempString = sTempString + cstr(lBlock.getAttrib(nLevelLoop, sAttributes(nAttributeLoop)))
			
			If not nAttributeLoop = Ubound(sAttributes) Then
				sTempString = sTempString + ebTab		
			End If			

		Next nAttributeLoop
	
		Print #7, sTempString

	Next nLevelLoop

	Close #7

End Sub

' PasteImage:
' Paste an image from a file (sFilePath) with size of nImageWidth x nImageHeight
' on screen position (nImageLocationX, nImageLocationY)
Sub PasteImage(ByVal sFilePath as String, ByVal nImageWidth as Long, ByVal nImageHeight as Long,_
			ByVal nImageLocationX as Long, ByVal nImageLocationY as Long, Optional ByVal sKey)

	If isMissing(sKey) Then
		sKey = "black"
	End If

	Dim nScreenWidth as Integer
	Dim nScreenHeight as Integer

	nScreenWidth = Display.XRes
	nScreenHeight = Display.YRes

	' EPrime uses the method LoadImage to load image files
	' However, this method does not put the image in the right position
	' Therefore, a buffer canvas must be used in order to gain access
	' to the Copy method, which copies the image from buffer canvas
	' to the right position of the screen
	Dim Cnvs as Canvas
	Dim BufferCnvs as Canvas
	
	' Set active canvas
	Set Cnvs = Display.Canvas
	' Set buffer canvas
	Set BufferCnvs = Display.CreateCanvas

	' Set the area of image pasting areas
	Dim BufferImage as Rect
	Dim CnvsImage as Rect

	BufferImage.Left = 0
	BufferImage.Right = nImageWidth
	BufferImage.Top = 0
	BufferImage.Bottom = nImageHeight

	CnvsImage.Left = nImageLocationX
	CnvsImage.Right = nImageLocationX + nImageWidth
	CnvsImage.Top = nImageLocationY
	CnvsImage.Bottom = nImageLocationY + nImageHeight
 	
	BufferCnvs.FillColor = cColor(sKey)

	' Load designated image onto buffer
	BufferCnvs.Clear
	BufferCnvs.LoadImage sFilePath
 
	BufferCnvs.SourceColorKey = cColor(sKey)

	'Copy image to screen
	Cnvs.Copy BufferCnvs, BufferImage, CnvsImage, ebEffectSourceColorKey

End Sub

' Temporary solution. Not working with large numbers yet
' nLength must be greater than 1
Function NormalizeLength(ByVal nNumber as Integer, ByVal nLength as Integer) as String

		Dim sZeros as String
	
		sZeros = "0000000000000"

		NormalizeLength = ""		

		If nNumber < 10 Then
			NormalizeLength	= mid(sZeros, 1, nLength - 1) + cstr(nNumber)
		Elseif nNumber < 100 Then
			NormalizeLength	= mid(sZeros, 1, nLength - 2) + cstr(nNumber)
		Elseif nNumber < 1000 Then
			NormalizeLength	= mid(sZeros, 1, nLength - 3) + cstr(nNumber)
		Elseif nNumber < 10000 Then
			NormalizeLength	= mid(sZeros, 1, nLength - 4) + cstr(nNumber)
		End If

	Exit Function
End Function

' SetUpTrialList:
' Fill a column in the list with single characters of your choice
' This is useful for setting up trial conditions.
'
' PARAMETERS:
' lBlock: the list you want to set
' nStart and nEnd: the numbers of the first and last rows that you want to fill.
' (end - start) must be equal to the length of the Conditions string.
'
' One day, the mysterious optional nStringLength parameter was added. Just don't worry about it.
'
' sAttrib: the title of the column you want to fill.
' sConditions: each character in the string represents each row in the column
'
' EXAMPLE: If I want to fill the column "Dim1" in list "Experiment" (a list with 20 rows)
' with 10 zeros and 10 ones, I would call SetUpTrialList(Experiment, 1, 20, "Dim1", "00000000001111111111"
' Remember to comment on what those 0s and 1s (or other numbers) mean.
'
' Author: LC
Sub SetUpTrialList(ByRef lBlock as List, ByVal nStart as Integer, ByVal nEnd as Integer,_
					ByVal sAttrib as String, ByVal sConditions as String, Optional ByVal nStringLength)
	
	If IsMissing(nStringLength) Then
		nStringLength = 1
	End If	

	Dim nIndex as Integer

	For nIndex = nStart to nEnd
		
		lBlock.SetAttrib nIndex, sAttrib, Mid(sConditions, (nIndex - nStart) * nStringLength + 1, nStringLength)

	Next nIndex

End Sub

' RandomizeString:
' Randomize Input String. The string is passed by reference.
'
' One day, the mysterious optional nStringLength parameter was added. Just don't worry about it.
'
' Based on the GP(Gordon Pang) algorithm
'
' Author: LC
Sub RandomizeString(ByRef sText as String, Optional ByVal nStringLength as Variant)

	If IsMissing(nStringLength) Then
		nStringLength = 1
	End If

	If nStringLength = 0 Then
		Debug.print "nStringLength cannot be 0. Good luck finding out why."
	End If	

	Dim tempString As String
	Dim nLength As Integer
	Dim k As Integer
	Dim rand As Integer

	nLength = Len(sText)

	If (nLength mod nStringLength = 0) Then

		for k = 1 to nLength step nStringLength
			rand = PRNG.Random(1, nLength/nStringLength)
			
			tempString = mid$(sText, (rand - 1) * nStringLength + 1, nStringLength)
			
			mid(sText, (rand - 1) * nStringLength + 1, nStringLength) = mid$(sText, k, nStringLength)
			
			mid(sText, k, nStringLength) = tempString
		next k
	Else
		
		Debug.print "Length of sText must be multiple of nStringLength. Good luck finding out why."

	End If

End Sub

' TextLine:
' Display a line of text.
'
' PARAMETERS:
' sText is the text to be displayed
' nPos is the vertical position of the text: 0.0 is the top, 0.5 is the middle, 1.0 is the bottom, etc.
'
' Optional input 1, nFontSize, is the font size, default 13
' Optional input 2, sTextColor, is the text color, default yellow
' Optional input 3, sTextBackColor, is the background text color, default black

' e.g. if you want to display "DLROW OLLEH" in Green and Font 13 in the Middle of the screen
' with Black Background, this is how TextLine should be called:

' TextLine "DLROW OLLEH", 0.5, , "green"
'
' Author: LC
Sub TextLine (ByVal sText as String, ByVal nPos as Double,  _
				Optional ByVal sTextColor, Optional ByVal nFontSize, _
				Optional ByVal sFontName, Optional ByVal sTextBackColor)

	If IsMissing(nFontSize) Then
		nFontSize = 20
	End If

	If IsMissing(sTextColor) Then
		sTextColor = "Yellow"
	End If

	If IsMissing(sTextBackColor) Then
		sTextBackColor = "Black"
	End If
	
	If IsMissing(sFontName) Then
		sFontName = "Courier New"
	End If

	Dim Cnvs As Canvas
	Dim nTextWidth As Long
	Dim nTextHeight As Long
	Dim nTextPos As Integer

	Dim nScreenWidth As Integer
	Dim nScreenHeight As Integer

	Set Cnvs = Display.Canvas

	nScreenWidth = Display.XRes
	nScreenHeight = Display.YRes
	
	Cnvs.TextColor = Ccolor(sTextColor)
	Cnvs.TextBackColor = Ccolor(sTextBackColor)
	Cnvs.FontSize = nFontSize
	Cnvs.FontName = sFontName

	Cnvs.CalculateTextSize sText, nTextWidth, nTextHeight

	nTextPos = nPos * nScreenHeight

	If sText = "clear" Then
		Cnvs.PenColor = ccolor("Black")
		Cnvs.FillColor = ccolor("Black")
		Cnvs.Rectangle 0, nTextPos, nScreenWidth, nTextHeight
		Exit Sub
	End If

	Cnvs.Text nScreenWidth/2 - nTextWidth/2, nTextPos, sText

End Sub

' ClickWait:
' Halt program until user clicks, thus solving the
' halting problem.
'
' Based on the MW algorithm.
' Don't ask me why there are two do loops.
'
' Author: LC
Sub ClickWait

	Do
		If Mouse.Buttons Then
			Exit Do
		End If
	Loop

	Do
		If Mouse.Buttons Then
		Else
			Exit Do
		End If
	Loop

End Sub

Sub SetRect (ByRef Region as Rect, ByVal nTop as Integer, ByVal nLeft as Integer,_
			 ByVal nBottom as Integer, ByVal nRight as Integer)

	Region.Top = nTop	
	Region.Left = nLeft
	Region.Bottom = nBottom
	Region.Right = nRight

End Sub

' ClickWait
' Wait until user click on one of the rectangles
' and return which rectangle the user clicked on
Sub ClickWaitRect (ByRef Areas() as Rect, ByRef nResponse as Integer)

	Mouse.ShowCursor True

	Dim nRectTotal as Integer
	Dim ptMouseCursor as Point
	Dim nRectNumber as Integer
	Dim CurrentRect as Rect

	nResponse = 0

	nRectTotal = UBound(Areas)

	Do
		If Mouse.Buttons Then

			Mouse.GetCursorPos ptMouseCursor.X, ptMouseCursor.Y
			
			For nRectNumber = 1 to nRectTotal
				
				CurrentRect = Areas(nRectNumber)

				If PointInRect(ptMouseCursor, CurrentRect) Then

					nResponse = nRectNumber
				
				End If

			Next nRectNumber

		End If
		
	Loop While nResponse = 0

	Mouse.ShowCursor False

End Sub

Sub DrawButton (ByRef Area as Rect, sLabel as String, Optional ByVal sPenColor, _
				Optional ByVal nFontSize, Optional ByVal sBackColor, Optional ByVal nThickness)

	If IsMissing(sPenColor) Then
		sPenColor = "blue"
	End If

	If IsMissing(sBackColor) Then
		sBackColor = "black"
	End If

	If IsMissing(nThickness) Then
		nThickness = 10
	End If
	
	If IsMissing(nFontSize) Then
		nFontSize = 30
	End If

	Dim nLetterX as Long
	Dim nLetterY as Long
	Dim Cnvs as Canvas

	Set Cnvs = Display.Canvas

	Cnvs.PenColor = Ccolor(sPenColor)
	Cnvs.PenWidth = nThickness
	Cnvs.FillColor = Ccolor(sBackColor)
	Cnvs.FontSize = 50
	Cnvs.TextColor = cColor(sPenColor)
	Cnvs.TextBackColor = cColor(sBackColor)
	
	Cnvs.Rectangle Area.Left, Area.Top, Area.Right - Area.Left, _
						Area.Bottom - Area.Top

	Cnvs.CalculateTextSize sLabel, nLetterX, nLetterY

	Cnvs.Text cint((Area.Left + Area.Right)/2 - nLetterX/2),_
			 cint((Area.Top + Area.Bottom)/2 - nLetterY/2),_
			 sLabel

End Sub

Sub DrawButtons (ByRef Areas() as Rect, ByRef Labels() as String, Optional ByVal sPenColor, _
				Optional ByVal nFontSize, Optional ByVal sBackColor, Optional ByVal nThickness)

	If Ubound(Areas) <> Ubound(Labels) Then
		Debug.print "Number of buttons and labels must be the same."
	End If

	If IsMissing(sPenColor) Then
		sPenColor = "blue"
	End If

	If IsMissing(sBackColor) Then
		sBackColor = "black"
	End If

	If IsMissing(nThickness) Then
		nThickness = 10
	End If
	
	If IsMissing(nFontSize) Then
		nFontSize = 30
	End If

	Dim nRectTotal as Integer
	Dim nRectNumber as Integer
	Dim CurrentRect as Rect
	Dim nLetterX as Long
	Dim nLetterY as Long
	Dim Cnvs as Canvas

	Set Cnvs = Display.Canvas

	Cnvs.PenColor = Ccolor(sPenColor)
	Cnvs.PenWidth = nThickness
	Cnvs.FillColor = Ccolor(sBackColor)
	Cnvs.FontSize = 50
	Cnvs.TextColor = cColor(sPenColor)
	Cnvs.TextBackColor = cColor(sBackColor)

	nRectTotal = Ubound(Areas)

	For nRectNumber = 1 to nRectTotal
		
		CurrentRect = Areas(nRectNumber)
		
		Cnvs.Rectangle CurrentRect.Left, CurrentRect.Top, CurrentRect.Right - CurrentRect.Left, _
						CurrentRect.Bottom - CurrentRect.Top

		Cnvs.CalculateTextSize Labels(nRectNumber), nLetterX, nLetterY

		Cnvs.Text cint((CurrentRect.Left + CurrentRect.Right)/2 - nLetterX/2), cint((CurrentRect.Top + CurrentRect.Bottom)/2 - nLetterY/2),	Labels(nRectNumber)

	Next nRectNumber


End Sub

' ClearScreen:
' Fill the screen with a color
'
' Based on MW algorithm
'
' PARAMETER:
' Optional input: sColor is the color that you want to fill
' the screen with. Personally I'd go for orange.
'
' Default color is black (Hence the name ClearScreen)
'
' Author: LC
Sub ClearScreen (Optional ByVal sColor as Variant)

	If isMissing(sColor) Then
		sColor = "black"
	End If

	Dim Cnvs As Canvas
	Set Cnvs = Display.Canvas

	Cnvs.Fillcolor = ccolor(sColor)
	Cnvs.Clear

End Sub

' Fixation:
' Create a fixation for a duration at nPos for nDuration
'
' PARAMETER:
' nDuration is the duration of display in milliseconds, default is 1000 (1 second)
' nPos must be an integer between 1 and 9
'
' Optional input 1 nDuration is the duration of the fixation
' Optional input 2 sTextColor is the color of the fixation
' Optional input 3 sTextBackColor is the color of the background for the fixation square
'
' Pos on screen:
' 1   2   3
' 4   5   6
' 7   8   9 
'
' Author: LC
Sub Fixation (ByVal nPos As Integer, Optional ByVal sTextColor As Variant, _
			Optional ByVal sTextBackColor As Variant)
	
	If ismissing(sTextColor) Then
		sTextColor = "Red"
	End If

	If ismissing(sTextBackColor) Then
		sTextBackColor = "Black"
	End If

	Dim Cnvs As Canvas
	Dim nTextSizeX As Long
	Dim nTextSizeY As Long
	Dim nScreenWidth As Long
	Dim nScreenHeight As Long

	Set Cnvs = Display.Canvas

	nScreenWidth = Display.XRes
	nScreenHeight = Display.YRes

	Cnvs.FontSize = 20
	Cnvs.TextBackColor = Ccolor(sTextBackColor)
	Cnvs.TextColor = Ccolor(sTextColor)
	Cnvs.CalculateTextSize "+", nTextSizeX, nTextSizeY

	Select Case nPos
		Case 1
			Cnvs.Text 40 - nTextSizeX / 2, 40 - nTextSizeY / 2, "+"
		Case 2
			Cnvs.Text nScreenWidth / 2 - nTextSizeX / 2, 40 - nTextSizeY / 2, "+"
		Case 3
			Cnvs.Text nScreenWidth - 40 - nTextSizeX / 2, 40 - nTextSizeY / 2, "+"
		Case 4
			Cnvs.Text 40 - nTextSizeX / 2, nScreenHeight / 2 - nTextSizeY / 2, "+"
		Case 5
			Cnvs.Text nScreenWidth / 2 - nTextSizeX / 2, nScreenHeight / 2 - nTextSizeY / 2, "+"
		Case 6
			Cnvs.Text Display.Xres - 40 - nTextSizeX / 2, nScreenHeight / 2 - nTextSizeY / 2, "+"
		Case 7
			Cnvs.Text 40 - nTextSizeX / 2, nScreenHeight - 40 - nTextSizeY / 2, "+"
		Case 8
			Cnvs.Text nScreenWidth / 2 - nTextSizeX / 2, nScreenHeight - 40 - nTextSizeY / 2, "+"
		Case 9
			Cnvs.Text nScreenWidth - 40 - nTextSizeX / 2, nScreenHeight - 40 - nTextSizeY / 2, "+"
	End Select

End Sub

' ============================================Code from Engle Lab======================================

option compare text
Option CStrings On

Dim trialweight As integer
Dim cnvs As Canvas
Dim offScreenCnvs As Canvas
Dim numberofoperations as integer

dim practiceRT as summation
dim spansum as summation
dim Operrors as summation
dim OpCrt as summation
dim TotalErrors as integer
dim speederrors as integer
dim accerrors as integer
dim spnscr as integer
Dim inputArray (99) as string
Dim correctArray () as string
'Dim correctArray (99) as string

'Type CellInfo is used to keep track of information related to specific
'cells within the grid.
Type CellInfo		
	ID As Integer
	Row As Integer
	Column As Integer
	XCoord As Integer
	YCoord As Integer
	Available As Boolean
	Selected As Boolean
	CellColor As String
	CellSize As Integer
	Contents As String
	RespRectTop As Integer
	RespRectLeft As Integer
End Type

Dim Grid(0 To 4, 0 To 3) As CellInfo	'9x9

dim x as integer
dim s as integer
dim cnt as integer
dim target as string


dim numbcorrect as integer
dim count as integer
dim endcount as integer


'Values set globally to allow users to easily modify the display
Dim CellWidth As Integer
Dim CellHeight As Integer
Dim xMargin As Integer
Dim yMargin As Integer
Dim CellSpacing As Integer
Dim intMaxRows As Integer
Dim intMaxCols As Integer
Dim ptClick As Point
Dim rectclear as Rect
Dim rectExit As Rect
Dim rectBlank As Rect
dim recttrue as Rect
dim rectfalse as rect
Dim foundClick As Boolean
dim e as integer
dim PracticeCount as integer
dim MathDuration as integer