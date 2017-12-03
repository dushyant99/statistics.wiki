//////////////////lecture 2
/*
console.log("Hello people");
for(var i=0;i<5;i++)
{
  console.log(i);
}
var j;
j=1;
do {

  console.log("i have arrived in class");
  j++;

} while (j<3);

var t=10;
var y=true;
while(y==true)
{

  if(t>5)
  {
  console.log("print this");
  t--;
}

  else {
    y=false;
  }

}


var p=-5
do {
  console.log(p);
  p=p+1;
} while (p);


var u=0;
do {
    u=u+1;
  console.log("entering  do");
  if(u==3)
  {
  console.log("ok");
continue;
}
  console.log("leaving do");

} while (u<6);
*/
///////////////////////////////////////////////////////////////////////lecture 3
/*
var a=[10,20,30,40];
var b=[22,33,44,55];

for (var v in a)
{
  //b[v] = a[v]*2
  console.log(a[v]*2);
}

console.log(a);

for (let v of b)
{
  console.log(v*2);
}

console.log(b);



var c=b;
for(let v in c)
{
  c[v]=c[v]+c[v];
}


for(let v of b)
{
  console.log(v);
}
//console.log(&a);

a=null;
console.log(typeof(a));
console.log(a);


obj1 ={
  a:1,
  b:2,
  c:3
};

console.log(obj1.a);
console.log(obj1.b);
console.log(obj1.c);

console.log(typeof(obj1));

 obj1.d=4;
 console.log(obj1);
 console.log(obj1['a']);


 var obj2={
           1:10,
           2:20,
           3:30
 };
 console.log(obj2);
 console.log(obj2['1']);

 console.log(obj2[2]);


 for(var v in obj2)
{
  console.log(obj2[v]);
}


var obj4=null;
var obj5=null;
var obj6=null;
console.log(obj4);
console.log(obj5);
console.log(obj6);

obj4 = {};
obj5 = {};
obj6 = {};

console.log(obj4);


obj4.a=1;
obj4.b=2;
obj4.c=3;
console.log(obj4);

obj5.a=4;
obj5.b=5;
obj5.c=6;
console.log(obj5);



obj6.a=7;
obj6.b=8;
obj6.c=9;
console.log(obj6);

obj4.r1=obj5;
console.log(obj4);

obj4.r2=obj6;
console.log(obj4);

obj6.r3=obj4;
  console.log(obj6);

*/
///////////////////////////////////////////////////////////////////lecture 4


var a=[91,20,3,63,63,73,7]
console.log(a)
console.log(a.length)


var max=a[0]
for(var i=1;i<a.length;i++)
{
  if(max < a[i])
  max=a[i]
}


console.log("the highest number in the array is: "+max)

var b=[-1,-32,71,97,83,41]

function findHighest(data)
{
  var max=data[0];
for(var i=1;i<data.length;i++)
if(max<data[i])
max=data[i]

return max

}


var r1=findHighest(a)
console.log("highest number found from function:"+r1);

var r2=findHighest(b)
console.log("highest number found from function:"+r2);




function findLowest(data)
{
  var low=data[0]
  for(var i=1;i<data.length;i++)
  if(low>data[i])
  low=data[i]

  return low

}

var p1=findLowest(a)
console.log("lowest number found from function: "+p1)

var p2=findLowest(b)
console.log("lowest number found from function: "+p2)

//we can also pass strings in this, will return the letter with ASCII value

w=[10,10,20,30,40,10,50,60,20];
function findFrequency(data,i)
{

var count=0;
for(var j=0;j<data.length;j++)
if(i==data[j])
count++;

return count;
}

var c=findFrequency(w,20);
console.log(c);


function mean(a)
{
  var sum=0;
  for(var i=0;i<a.length;i++)
  sum=sum+a[i];


  return sum/a.length;
}


var s=mean(w);
console.log("the mean of the given array: "+s);



