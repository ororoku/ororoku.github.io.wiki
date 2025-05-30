# インデントを揃えるマクロ
2025/05/30

例えば小説では、「」から始まる行はインデントなし、それ以外の行はインデントありで書く。マクロで一括で揃えるには以下の様にする。インデントは全角スペースを使う。
```vba
Sub SetIndentForNovel()
    Dim para As Paragraph
    Dim paraText As String
    
    For Each para In ActiveDocument.Paragraphs
        paraText = Trim(para.Range.Text)
        
        If paraText <> "" Then
            ' 段落先頭が「」で始まる場合（会話文）
            If Left(paraText, 1) = "「" Then
                ' インデントなし
                para.FirstLineIndent = 0
                ' 先頭に全角スペースが入っていたら削除（念のため）
                If Left(para.Range.Text, 1) = "　" Then
                    para.Range.Characters(1).Delete
                End If
            Else
                ' 地の文の場合：先頭に全角スペースを挿入
                If Left(para.Range.Text, 1) <> "　" Then
                    para.Range.InsertBefore Text:="　"
                End If
                ' インデント書式を解除
                para.FirstLineIndent = 0
            End If
        End If
    Next para
End Sub
```
