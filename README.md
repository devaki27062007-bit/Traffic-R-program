# Traffic-R-program

traffic <- data.frame(
  Day = 1:15,
  Vehicle = c(45000,48000,50000,52000,60000,65000,68000,70000,74000,78000,82000,86000,90000,95000,100000),
  Fuel_Consumption = c(3200,3400,3600,3800,4100,4500,4900,5200,5500,5900,6300,6700,7000,7600,8100),
  Travel_Time = c(35,38,48,42,45,48,52,55,58,62,65,68,72,75,80)
)
print("Dataset:")
print(traffic)
print("Structure of dataset:")
str(traffic)
plot(traffic$Day, traffic$Vehicle, type = "l",
     col = "blue", lwd = 2,
     xlab = "Day", ylab = "Number of Vehicles",
     main = "Vehicles Over Days")
barplot(traffic$Fuel_Consumption,
        names.arg = traffic$Day,
        col = "orange",
        xlab = "Day", ylab = "Fuel Consumption",
        main = "Fuel Consumption per Day")
plot(traffic$Vehicle, traffic$Fuel_Consumption,
     col = "red", pch = 19,
     xlab = "Number of Vehicles",
     ylab = "Fuel Consumption",
     main = "Vehicle vs Fuel Consumption")
abline(lm(Fuel_Consumption ~ Vehicle, data = traffic), col = "blue", lwd = 2)
hist(traffic$Travel_Time,
     col = "green",
     xlab = "Travel Time",
     main = "Histogram of Travel Time",
     border = "black")
