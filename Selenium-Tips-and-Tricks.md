## Drag and Drop

        'Action dragUnit = builder.clickAndHold(cardShooterIcon)
                .moveToElement(slotE)
                .release().build();
        dragUnit.perform();'

## Find all elements by class and click on it

        'List<WebElement> suns =  getDriver().findElements(By.className("Sun_Clone_"));
        
        for (WebElement s: suns) {
            s.click();
        }'

![https://github.com/AutoplayAutomation/AutoPlay/blob/master/Documentation/img/ezgif-2-84a822634122.gif](sample)