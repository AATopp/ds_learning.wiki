## Inputs 
![Example inputs](https://github.com/AATopp/ds_learning/blob/master/Inputs1.PNG)
![Example inputs](https://github.com/AATopp/ds_learning/blob/master/Inputs2.PNG)
![Where to use inputs](https://github.com/AATopp/ds_learning/blob/master/Inputs3.PNG)

#### Add select input named "sex" to choose between "M" and "F"
#### Add plot output to display top 10 most popular names
`
ui <- fluidPage(
  titlePanel("What's in a Name?"),
  selectInput( 'sex', 'select sex', selected = 'F', choices = c('F', 'M')),
  plotOutput('plot_top_10_names')
)
`
#### Render plot of top 10 most popular names
#### Get top 10 names by sex and year
#### MODIFY CODE BELOW: Filter for the selected sex
#### Plot top 10 names by sex and year

`
server <- function(input$sex, output, session){
  output$plot_top_10_names <- renderPlot({
    top_10_names <- babynames %>% 
      filter(sex == "F") %>% 
      filter(year == 1900) %>% 
      top_n(10, prop)
    ggplot(top_10_names, aes(x = name, y = prop)) +
      geom_col(fill = "#263e63")
  })
}
`

`
shinyApp(ui = ui, server = server)
` 
![Outputs1](https://github.com/AATopp/ds_learning/blob/master/Outputs1.PNG)
![Outputs2](https://github.com/AATopp/ds_learning/blob/master/Outputs2.PNG)
![Outputs3](https://github.com/AATopp/ds_learning/blob/master/Output3.PNG)
![Outputs4](https://github.com/AATopp/ds_learning/blob/master/Outputs4.PNG)
![Outputs5](https://github.com/AATopp/ds_learning/blob/master/Outputs5.PNG)

# Themes and layouts 

![Layouts1](https://github.com/AATopp/ds_learning/blob/master/Layouts1.PNG)
![Layouts2](https://github.com/AATopp/ds_learning/blob/master/Layouts2.PNG)
![Layouts3](https://github.com/AATopp/ds_learning/blob/master/Layout3.PNG)
![Layouts4](https://github.com/AATopp/ds_learning/blob/master/Layouts4.PNG)