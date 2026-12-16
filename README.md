# Workout-Ideas-and-Diet-NutriTrack-Mobile-Application-
This project involved developing a fitness and nutrition mobile application for Android users. The app provided workout plans, diet suggestions, BMI calculation, calorie tracking, hydration monitoring, and recovery support based on user fitness goals and personal details
 // File: BMICalculator.kt
 //This module handles the core logic for the health recommendation engine fun calculateHealthMetrics(weight: Float, height: Float):
 HealthStatus {      val heightInMeters = height / 100     
 val bmiValue = weight / (heightInMeters * heightInMeters)     
 return when {         
 bmiValue < 18.5 -> HealthStatus.UNDERWEIGHT       
 bmiValue in 18.5..24.9 -> HealthStatus.NORMAL         
 bmiValue in 25.0..29.9 -> HealthStatus.OVERWEIGHT         
 else -> HealthStatus.OBESE     
 }
 }  
