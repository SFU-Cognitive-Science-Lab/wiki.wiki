Ok the formatting is gay...

Click edit and grab the text.

' Draw image at a certain location
' Five input parameters are required
'
' Location x and y: the top left corner of the image
' Image: the filename of the image
' Image width and height: nope, it doesn't calculate it for you
'
' Author: LC
Sub DrawImage (ByVal nLocationX as Integer, ByVal nLocationY as Integer,_
            ByVal sImage as String, ByVal nImageWidth as Integer, ByVal nImageHeight as Integer)

    Dim Cnvs as Canvas
    Dim Cnvs2 as Canvas
    Dim Source as Rect
    Dim Destination as Rect

    Set Cnvs = Display.Canvas
    Set Cnvs2 = Display.CreateCanvas

    Source.Top = 0
    Source.Left = 0
    Source.Right = nImageWidth
    Source.Bottom = nImageHeight

    Destination.Top = nLocationY
    Destination.Left = nLocationX
    Destination.Right = Destination.Left + nImageWidth
    Destination.Bottom = Destination.Top + nImageHeight

    Cnvs2.LoadImage sImage
    Cnvs.Copy Cnvs2, Source, Destination

End Sub

' Fill a column in the list with single characters of your choice
'
' Block: the name of the list
'
' Start and end: the numbers of the first and last rows that you want to fill.
' (end - start) must be equal to the length of the Conditions string.
'
' Attrib: the title of the column you want to fill.
'
' Conditions: each character in the string represents each row in the column
'
' EXAMPLE: I want to fill the column "Dim1" in list "Experiment", a list with 20 rows,
' with 10 zeros and 10 ones, so I call SetUpTrialList(Experiment, 1, 20, "Dim1", "00000000001111111111"
' Remember to comment on what those numbers mean.
'
' Author: LC
Sub SetUpTrialList(ByRef lBlock as List, ByVal nStart as Integer, ByVal nEnd as Integer,_
                    ByVal sAttrib as String, ByVal sConditions as String)
    
    Dim nIndex as Integer

    For nIndex = nStart to nEnd
        
        lBlock.SetAttrib nIndex, sAttrib, Mid(sConditions, nIndex - nStart + 1, 1)

    Next nIndex

End Sub

' Randomize Input String
'
' Based on the GP algorithm
'
' Author: LC
Sub RandomizeString(ByRef sText as String)

    Dim tempChar As String
    Dim nLength As Integer
    Dim k As Integer
    Dim rand As Integer

    nLength = Len(sText)

    for k = 1 to nLength
        rand = PRNG.Random(1, nLength)
        tempChar = mid$(sText, rand, 1)
        mid(sText, rand, 1) = mid$(sText, k, 1)
        mid(sText, k, 1) = tempChar
    next k

End Sub

' Display a line of text
'
' sText is the text to be displayed
'
' nPos is the position of the text
' 0.0 is the top, 0.5 is the middle, 1.0 is the bottom, etc.
'
' optional input 1 is the font size, default 13
'
' optional input 2 is the text color, default yellow
'
' optional input 3 is the background text color, default black

' e.g. if you want to display "DLROW OLLEH" in green and font 13 in the middle of the screen
' with black background, this is how TextLine should be called:

' TextLine("DLROW OLLEH", 0.5, ,"green")
'
' Author: LC
Sub TextLine (ByVal sText as String, ByVal nPos as Double, _
Optional ByVal nFontSize, Optional ByVal sTextColor, Optional ByVal sTextBackColor)

    If IsMissing(nFontSize) Then
        nFontSize = 13
    End If

    If IsMissing(sTextColor) Then
        sTextColor = "Yellow"
    End If

    If IsMissing(sTextBackColor) Then
        sTextBackColor = "Black"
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

' Halt program until user clicks
'
' Based on MW algorithm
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

' Fill the screen with a color
'
' Based on MW algorithm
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

'
' Create a fixation for a duration at nPos for nDuration
'
' nDuration is the duration of display in milliseconds, default is 1000 (1 second)
'
' nPos must be an integer between 1 and 9
'
' Pos on screen:
' 1   2   3
' 4   5   6
' 7   8   9 
'
' Author: LC
Sub Fixation (ByVal nPos As Integer, Optional ByVal nDuration As Variant, _
Optional ByVal sTextColor As Variant, Optional ByVal sTextBackColor As Variant)
    
    If ismissing(nDuration) Then
        nDuration = 1000
    End If    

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

    Cnvs.FontSize = 15
    Cnvs.TextBackColor = Ccolor(sTextBackColor)
    Cnvs.TextColor = Ccolor(sTextColor)
    Cnvs.CalculateTextSize "+", nTextSizeX, nTextSizeY

    'size 25 15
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

     Sleep nDuration
    
    Cnvs.Fillcolor = ccolor("Black")
    Cnvs.Clear    

End Sub