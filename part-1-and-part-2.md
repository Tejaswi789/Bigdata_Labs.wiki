
# LAB ASSIGNMENT-1


## Team details

## Team id -10

## Sumanth Sanakkayala-22

## Nikhil Shravan Krishna Sanka-23
 
## Tejaswi Ayyadapu-2


This lab assignment deals with understanding the concepts of hadoop - map reduce and also implementing a map reduce algorithm to find the mutual friends concept.Making queries to analyse the data using solr and Hive concepts


# PART-1

### Objective:
Implement MapReduce algorithm for finding Facebook common friends  problem and run the MapReduce job on Apache Hadoop

### Approach:
First, take the input 
 "A -> B C D, B -> A C D E, C -> A B D E, D -> A B C E, E -> B C D" 
 map phase- finding the mutual friends of two people. Group them based on the key pair and finally reduce them to get the mutual friends list.

### Mapper code:

![](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part1/Documentation/1.JPG)

### Reducer code

![](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part1/Documentation/2.JPG)

### Main class:

![](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part1/Documentation/3.JPG)

### Output after Hadoop configuration

[](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part1/Documentation/4.JPG)

![](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part1/Documentation/5.JPG)

### Map reduce representation

![](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part1/Documentation/6.JPG)

#  Part2:

Implementing Map Reduce algorithm to perform analysis on Youtube dataset.

## 1.Find out what are the top 5 categories with maximum number of videos uploaded.

### Mapper class:


![](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part2/Documentation/n3.JPG)

## Reducer class:

![](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part2/Documentation/n4.JPG)

## Output After Hadoop configuration:


![](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part2/Documentation/n1.JPG)

## Output 

![](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part2/Documentation/n2.JPG)

## 2. Find the top 10 rated videos on youtube.

## Mapper class:

![](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part2/Documentation/n5.JPG)

## Reducer class:

![](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part2/Documentation/n6.JPG)

## Output After Hadoop Configuration

![](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part2/Documentation/n7.JPG)

## Printing Top 10

![](https://github.com/Tejaswi789/Bigdata_Labs/blob/master/Lab1/part2/Documentation/n8.JPG)