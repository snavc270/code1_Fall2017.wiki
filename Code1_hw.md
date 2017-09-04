//Pseudo Code Activity Homework: Washing Dishes 
  //Variables:
      //Sink (Elongated rectangle)
      //Soap (Small rectangle)
      //Dirty dishes (ellipse)
      //Sponge (rectangle)
      //Dish drain (square)
      //Towel (triangle)
      //Cabinet (tall rectangle)
  //Commands: Wash, dry, place 
  
int w;
int h;
int r;
int g;
int b;
// Colors of dishes will be RGB
float myFloat;
String myString;

void setup() {
  myString = "Do the dishes";
  w = 500;
  h = 500;
  size(500,500);
 background(100, 25, 45);  
 //This should be maroon
noStroke(); 
} 

void draw() {
  
  fill(255,200,200);
  rect(0,400,500,100);
  noStroke();
  }
  
  fill(255, 50, 50);
  rect(50,250,100,100);
  noStroke();
  
  fill(25,75,100);
  ellipse(500/2, 500/2, 50, 50);
  noStroke();
  
  fill(r,g,b);
  rect(250,250,50,50);
  
  fill(255, 0, 0);
  rect(width*.25, height*.25, 100, 100);

  fill(200,25,100);
  triangle(75,150,100,250,200,50);
  noStroke();
  
  fill(200,150,50);
  rect(0,400,300,50);
  noStroke();
  
  fill (100, 100, 250);
  textSize(30);
  text(myString,150,100);
}