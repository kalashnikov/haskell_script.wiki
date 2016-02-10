## Haskell

- [Haskell趣味指南 網頁版](http://learnyoua.haskell.sg/content/zh-tw/index.html)
- [State of the Haskell ecosystem](https://github.com/Gabriel439/post-rfc/blob/master/sotu.md#ide-support)

[TOC]

------

### Ch.1

#### Simple

``` haskell
succ 8
-- 9

92 `div` 10
-- 9

[1,2,3,4] ++ [9,10,11,12]  
-- [1,2,3,4,9,10,11,12]

"hello" ++ " " ++ "world"  
-- "hello world" 

['w','o'] ++ ['o','t']
-- "woot"

"Steve Buscemi" !! 6
-- 'B'
```



#### List Operation

``` haskell
--------------------
-- List Operation --
--------------------

head [5,4,3,2,1] 
-- 5

tail [5,4,3,2,1] 
-- [4,3,2,1]

init [5,4,3,2,1]
-- [5,4,3,2]

last [5,4,3,2,1]
-- 1

length [5,4,3,2,1]
-- 5 

null [1,2,3,4] 
-- False

reverse [5,4,3,2,1] 
-- [1,2,3,4,5] 

take 3 [5,4,3,2,1]
-- [5,4,3]

take 5 [1,2]
-- [1,2]

drop 3 [8,4,2,1,5,6] 
-- [1,5,6]

maximum [1,9,2,3,5] 
-- 9

minimum [1,9,2,3,5] 
-- 1

sum [1,2,3,4] 
-- 10 

product [6,2,1,2]
-- 24

4 `elem` [3,4,5,6]
-- True

10 `elem` [3,4,5,6]
-- False
```



#### Range Closure

``` haskell
-------------------
-- Range Closure --
-------------------

[3..5] 
-- [3,4,5] Range

take 24 [13,26..]
--[13,26,39,52,65,78,91,104,117,130,143,156,169,182,195,208,221,234,247,260,273,286,299,312]

take 10 (cycle [7,8,9])
-- [7,8,9,7,8,9,7,8,9,7]

take 10 (repeat 7)
-- [7,7,7,7,7,7,7,7,7,7]

replicate 3 10
-- [10,10,10]

[0.1, 0.3 .. 1]
-- [0.1,0.3,0.5,0.7,0.8999999999999999,1.0999999999999999]
```



#### List comprehension

``` haskell
------------------------
-- List comprehension --
------------------------

[x*2 | x<-[1..10]]
-- [2,4,6,8,10,12,14,16,18,20]

[x*2 | x<-[1..10], x*2 >= 12]
-- [12,14,16,18,20]

[x*2 | x<-[50..100], x `mod` 7 == 3]
-- [104,118,132,146,160,174,188]

take 10 [x | x <- [10..100], y <- [2, 7, 13, 19], x `mod` y == 0 ]
-- [10,12,13,14,14,16,18,19,20,21]

length' xs = sum [1 | _ <- xs] 

xxs = [[1,2,3,4], [5,6,7,8],[9,10,11,12]]
[ [x| x<-xs, even x] | xs <- xxs]
-- [[2,4],[6,8],[10,12]]

```



#### Tuple

``` haskell
(50, 50.4, "hello", 'b') 
-- (50, 50.4, "hello", 'b') 


[[1,2],[3,4,5],[6,7]]
-- [[1,2],[3,4,5],[6,7]]

[(1,2),(3,4,5),(6,7)]
-- Illegal.

fst (8,11)
-- 8

snd ("Wow", False) 
-- False

snd ("Wow", False, 3)
-- Illegal. fst, snd only applicable to pair tuple.

zip [1..] ["apple", "orange", "cherry", "mango"]
-- [(1,"apple"),(2,"orange"),(3,"cherry"),(4,"mango")]

rightTriangle = [(a,b,c) | c <- [1..10], a <- [1..c], b <- [1..a], a^2 + b^2 == c^2, a+b+c == 24]
rightTriangle
-- [(8,6,10)]
```



------

### Ch.2  Type

> Strong type is Haskell's secret weapon

``` haskell
fact :: Integer -> Integer 
fact n = product [1..n] 

fact 50
-- 30414093201713378043612608166064768844377641568960512000000000000

circum :: Float -> Float 
circum r = 2 * pi * r 

circum' :: Double -> Double 
circum' r = 2 * pi * r 

circum 4.0
-- 25.132742

circum' 4.0
-- 25.132741228718345
```



#### Type Class

``` haskell
:t fst
-- fst :: (a, b) -> a

:t (==)
-- (==) :: Eq a => a -> a -> Bool

:t (>)
-- (>) :: Ord a => a -> a -> Bool

:t show
-- show :: Show a => a -> String

:t read
-- read :: Read a => String -> a

read "5"
-- *** Exception: Prelude.read: no parse

read "5" :: Int
-- 5

read "5" :: Float
-- 5.0

:t [1..10]
-- [1..10] :: (Enum t, Num t) => [t]

minBound :: Int
-- -9223372036854775808

maxBound :: Char
-- '\1114111'

:t 20
-- 20 :: Num a => a

:t length
-- length :: Foldable t => t a -> Int

fromIntegral(length [1,2,3,4]) + 3.2
-- 7.2
```

------

### Ch.3

#### Factorial

``` haskell
factorial :: Int -> Int 
factorial 0 = 1
factorial n = n * factorial(n-1)
```

#### head

``` Haskell
head' :: [a] -> a 
head' [] = error "Can't call head on empty list." 
head' (x:_) = x
```

#### firstLetter

``` haskell
firstLetter' :: String -> String 
firstLetter' "" = "Empty string." 
firstLetter' all@(x:xs) = "The first letter of " ++ all ++ " is " ++ [x]
```

#### BMI

``` haskell
bmiTell :: Double -> Double -> String
bmiTell weight height 
  | bmi <= 18.5 = "Underweight"
  | bmi <= 25.0 = "Normal"
  | bmi <= 30.0 = "Fat"
  | otherwise = "Whale"
  where bmi = weight / height ^ 2 
```

#### initials

``` haskell
initials :: String -> String -> String 
initials firstname lastname = [f] ++ ". " ++ [l] ++ "."
  where (f:_) = firstname 
        (l:_) = lastname
```

#### describeList

``` haskell
describeList :: [a] -> String
describeList ls = "This list is " ++ case ls of [] -> "empty." 
                                                [x] -> "a singleton list."
                                                xs -> "a longer list."
```

------

### Ch.4 Recursion

#### Small function

``` haskell
-- Maximum 
max' :: (Ord a) => [a] -> a
max' [] = error "max of empty list"
max' [x] = x
max' (x:xs) = max x (max' xs)

-- Replicate
rep' :: Int -> a -> [a] 
rep' n x 
  | n <= 0 = []
  | otherwise = x:rep' (n-1) x
  
-- take n
take' :: (Num i, Ord i) => i -> [a] -> [a]
take' n _
  | n <= 0 = []
take' n [] = []
take' n (x:xs) = x:take' (n-1) xs

-- reverse
reverse' :: [a] -> [a] 
reverse' [] = []
reverse' (x:xs) = reverse' xs ++ [x]

-- zip
zip' :: [a] -> [b] -> [(a,b)] 
zip' _ [] = [] 
zip' [] _ = [] 
zip' (x:xs) (y:ys) = (x,y):zip' xs ys

-- elem
elem' :: (Eq a) => a -> [a] -> Bool
elem' a [] = False
elem' a (x:xs) 
  | a == x    = True
  | otherwise = a `elem'` xs 
```

#### Quick Sort

``` haskell
quicksort :: (Ord a) => [a] -> [a] 
quicksort [] = [] 
quicksort (x:xs) = 
  let smallOrEuqal = [a | a <- xs, a <= x ]
      larger       = [a | a <- xs, a  > x ]
  in quicksort smallOrEuqal ++ [x] ++ quicksort larger
```

------

### Ch.5 High-level function

``` haskell
applyTwice :: (a -> a) -> a -> a 
applyTwice f x = f (f x) 
```

``` haskell
zipWith' :: ( a -> b -> c ) -> [a] -> [b] -> [c] 
zipWith' _ [] _ = []
zipWith' _ _ [] = []
zipWith' f (x:xs) (y:ys) = f x y : zipWith' f xs ys
```

``` haskell
flip' :: (a -> b -> c) -> b -> a -> c 
flip' f y x = f x y
```

``` haskell
map' :: (a->b) -> [a] -> [b] 
map' _ [] = [] 
map' f (x:xs) = f x : map f xs
```

``` haskell
filter' :: (a->Bool) -> [a] -> [a]
filter' _ [] = []
filter' p (x:xs)
  | p x       = x : filter' p xs 
  | otherwise = filter' p xs
```

``` haskell
-- 所有小於10000的奇數平方合
sum (takeWhile (<10000) (filter odd (map (^2) [1..])))
-- 166650
```

``` haskell
-- Collatz sequence
chain :: Integer -> [Integer] 
chain 1 = [1] 
chain n 
  | even n = n:chain (n `div` 2)
  | odd  n = n:chain (n*3  +  1)

numLongChains :: Int
numLongChains = length (filter isLong (map chain [1..100]) ) 
  where isLong xs = length xs > 15

length ( filter (\xs -> length xs > 15) ( map chain [1..100]) )
```

#### `foldl/foldr`

``` haskell
sum' :: (Num a) => [a] -> a 
-- sum' xs = foldl (\acc x->acc + x) 0 xs 
sum' = foldl (+) 0 
```

``` haskell
map' :: (a->b) -> [a] -> [b]
-- foldr, acc is at right side, and use ':' to append
map' f xs = foldr (\x acc -> f x : acc) [] xs

-- foldl, acc is at left side, and use '++' to append, not as fast as ':' 
-- Also, foldl cannot handle infinity list
-- map' f xs = foldl (\acc x -> acc ++ [f x]) [] xs
```

``` haskell
elem' :: (Eq a) => a -> [a] -> Bool
elem' y ys = foldr (\x acc -> if x == y then True else acc) False ys
```

``` haskell
reverse' :: [a] -> [a] 
-- reverse' = foldl (\acc x -> x : acc) [] 
reverse' = foldl (flip (:)) [] 

-- reverse' [3,4,5,6]
-- flip (:) (flip (:) (flip(:) (flip(:) [] 3) 4) 5) 6
```

``` haskell
filter' :: (a->Bool) -> [a] -> [a]
filter' p = foldr (\x acc -> if p x then x:acc else acc) [] 
```

``` haskell
last' :: [a] -> a 
last' = foldl1 (\_ x -> x)
```

``` haskell
map (negate . sum .tail) [[1..5],[3..6],[1..7]]
-- [-14,-15,-27]
```

``` haskell
sqrtSums :: Int 
sqrtSums = length (takeWhile (<1000) (scanl1 (+) (map sqrt [1..]))) + 1
```

``` haskell
oddSquareSum :: Integer
oddSquareSum = sum . takeWhile (<1000) . filter odd $ map (^2) $ [1..]  
```

------

### Ch.6 Module

#### Data.List

- `words`: Split words by space
- `group`: group adjacent  words 

``` haskell
import Data.List 

wordNums :: String -> [(String, Int)]
wordNums = map (\ws -> (head ws, length ws)) . group . sort .words 

wordNums "word word hello 1 3 2 2 3"
-- [("1",1),("2",2),("3",2),("hello",1),("word",2)]
```

#### `Data.Char`

- `Chr` : Character to integer
- `Old`:  Integer to Character

``` haskell
import Data.Char

encode :: Int -> String -> String
-- encode offset msg = map (\c -> chr $ ord c + offset) msg
encode offset msg = map ( chr . (+ offset) . ord ) msg  

decode :: Int -> String -> String 
decode offset msg = encode (negate offset) msg
```

#### `Maybe` & `find`

``` haskell
digitSum :: Int -> Int 
digitSum = sum . map digitToInt . show

firstTo :: Int -> Maybe Int
firstTo n = find (\x -> digitSum x == n) [1..]
```

#### Associate storage

``` haskell
findKey :: (Eq k) => k -> [(k,v)] -> Maybe v 
-- findKey key [] = Nothing
-- findKey key ((k,v):xs)
--   | key == k = Just v
--   | otherwise = findKey key xs

findKey key xs = foldr (\(k,v) acc -> if key == k then Just v else acc) Nothing xs

import qualified Data.Map as Map

db :: Map.Map Int String 
db = Map.fromList [(1,"Kala"), (2,"Ashley"),(3,"Mom")]
```

#### fromListWith: Duplicate value concat into String

``` haskell
db2 = [(1,"Kala"), (2,"Ashley"), (3,"Mom"), (3,"Dad")]
db2Map :: (Ord k) => [(k, String)] -> Map.Map k String
db2Map xs = Map.fromListWith add xs 
  where add num1 num2 = num1 ++ ", " ++ num2
  
db2Map db2
-- fromList [(1,"Kala"),(2,"Ashley"),(3,"Dad, Mom")]
```

#### fromListWith: Duplicate value into List

``` haskell
db2 = [(1,"Kala"), (2,"Ashley"), (3,"Mom"), (3,"Dad")]
db2Map :: (Ord k) => [(k, a)] -> Map.Map k [a] 
db2Map xs = Map.fromListWith (++) $ map (\(k,v) -> (k, [v])) xs 

-- db2Map db2
-- fromList [(1,["Kala"]),(2,["Ashley"]),(3,["Dad","Mom"])]
```

#### fromListWith

``` haskell
Map.fromListWith max [(2,3),(2,4),(1,3),(1,5)]
-- fromList [(1,5),(2,4)]

Map.fromListWith (+) [(2,3),(2,4),(1,3),(1,5)]
-- fromList [(1,8),(2,7)]
```

------

### Ch.7 Data

``` haskell
data Shape = Circle Float Float Float | Rectangle Float Float Float Float
  deriving (Show) 

area :: Shape -> Float
area (Circle _ _ r) = pi * r ^ 2
area (Rectangle x1 y1 x2 y2) = (abs $ x2 - x1) * (abs $ y2 - y1)
```

``` haskell
data Point = Point Float Float deriving (Show) 
data Shape = Circle Point Float | Rectangle Point Point deriving (Show) 

area :: Shape -> Float
area (Circle _ r) = pi * r ^ 2
area (Rectangle (Point x1 y1) (Point x2 y2)) = (abs $ x2 - x1) * (abs $ y2 - y1)


nudge :: Shape -> Float -> Float -> Shape
nudge ( Circle (Point x y) r ) a b = Circle (Point (x+a) (y+b)) r 
nudge (Rectangle (Point x1 y1) (Point x2 y2)) a b = 
  Rectangle (Point (x1+a) (y1+b)) (Point (x2+a) (y2+b))

baseCircle :: Float -> Shape 
baseCircle r = Circle (Point 0 0) r 

baseRect :: Float -> Float -> Shape
baseRect width height = Rectangle (Point 0 0) (Point width height) 
```

``` haskell
data Car = Car { company :: String
               , model   :: String 
               , year    :: Int
               } deriving (Show)
               
Car { company="Ford", year = 1967, model="Mustang" }
-- Car {company = "Ford", model = "Mustang", year = 1967}
```

#### `deriving` examples

``` haskell
data Day = Monday | Tuesday | Wednesday | Thursday | Friday | Saturday | Sunday deriving (Eq, Ord, Show, Read, Bounded, Enum)

read "Wednesday" :: Day
-- Wednesday

Saturday > Friday
-- True

Monday `compare` Wednesday
-- LT

minBound :: Day
-- Monday

maxBound :: Day
-- Sunday

succ Monday
-- Tuesday
```

#### Locker example for `Either Left | Right`

``` haskell
data LockerState = Taken | Free deriving (Show, Eq)

-- Alias
type Code = String 
type LockerMap = Map.Map Int (LockerState, Code) 

lockerLookup :: Int -> LockerMap -> Either String Code 
lockerLookup lockerNum map = case Map.lookup lockerNum map of 
    Nothing -> Left $ "Locker" ++ show lockerNum ++ " doesn't exist!"
    Just (state, code) -> if state /= Taken 
                          then Right code 
                          else Left $ "Locker" ++ show lockerNum ++ " is already taken!"

lockers :: LockerMap 
lockers = Map.fromList 
  [(100, (Taken, "ZD39I"))
  ,(101, (Free, "JAH3I")) 
  ,(103, (Free, "IQSA9")) 
  ,(105, (Free, "QOTSA")) 
  ,(109, (Taken, "893JJ")) 
  ,(110, (Taken, "99292"))
  ]

lockerLookup 101 lockers
-- Right "JAH3I"

lockerLookup 100 lockers
-- Left "Locker100 is already taken!"

lockerLookup 102 lockers
-- Left "Locker102 doesn't exist!"
```



------

