# **Xaml**

### Button Event Click use Command

`
  <Button Grid.Row="0" Margin="5" Content="im button 1" Command="{Binding ElementName=buttonCommand}" CommandParameter="hi" Background="#dedede"/>
`

# **Code**


`
    ICommand buttonCommand { get; set; }

    buttonCommand  = new ICommand(onClick);

    void onClick(object obj)
    {
        Debug.WriteLine("Clicked!");
    }
