Welcome to the pessoal wiki!
<!DOCTYPE html>
<html lang="en">
<head>
   <meta charset="UTF-8">
   <meta http-equiv="X-UA-Compatible" content="IE=edge">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <title>Document</title>
</head>
<body>

<h2>impressao cursos </h2>
   
</body>
</html>
<?php

$lacos = [

     'agropecuaria' => [
          [
         'cleitin' => [
             [
             'agua' => [
                       [     
                        'nota1' => 7.5,
                        'nota2' => 8
                       ]

         
                       ],

             'quimica' => [
                       [     
                        'nota1' => 9,
                        'nota2' => 6

                       ]

         
                       ],
 
            ],

         'geografia' => [
                       [     
                        'nota1' => 10,
                        'nota2' => 5
                       ]

         
                       ],


     ], 

     


           


 
          ], //aluno1
  
            [
         'jeovana' => [
             [
             'agua' => [
                       [     
                        'nota1' =>  7,
                        'nota2' => 8
                       ]

         
                       ],

             'quimica' => [
                       [     
                        'nota1' => 5,
                        'nota2' => 7
                       ]

         
                       ],
 
            ],

         'geografia' => [
                       [     
                        'nota1' => 7.5,
                        'nota2' => 8
                       ],

                       

         
                       ],


     ]

     


           



     ]//aluno2









    ], //curso


         'informatica' => [
             
               [
        
            'yuri' => [
             [
             'bd' => [
                       [     
                        'nota1' => 7,
                        'nota2' => 6

                       ],

         
                       ],

             'psw' => [
                       [     
                        'nota1' => 9,
                        'nota2' => 8
                       ]
         
                       ],
 
            ],

         'asw' => [
                       [     
                        'nota1' => 5,
                        'nota2' => 10
                       ],

                      

         
                       ],


     ], 

     


           


 
          ], //aluno1
  
            [
         'neto ' => [
             [
             'bd' => [
                       [     
                        'nota1' =>6.7,
                        'nota2' => 6
                       ],

         
                       ],

             'psw' => [
                       [     
                        'nota1' => 5,
                        'nota2' => 7

                       ]
         
                       ],
 
            ],

         'asw' => [
                       [     
                        'nota1' => 5.6,
                        'nota2' => 8.6
                       ],

         
                       ],


     ]

     


           



     ]//aluno2









    ] //curso







]; //array


//print_r(array_values($lacos));

foreach($lacos as $cursos => $cursos ){
   echo '<pre>';
   echo $cursos;
   echo '</pre>';

}





?>  

<h2>impressao alunos</h2>

<?php

foreach($lacos as $cursos => $geral ){
   foreach($geral as $aluno => $geral1){
      foreach($geral1 as $aluno1 => $geral2 ){
   echo '<pre>';
   echo $aluno1;
   echo '</pre>';
  
  
  
      }
 }

}



?>

<h2>media</h2>
<?php




$media = ($lacos ['informatica'] ['neto'] ['bd'] ['nota1'] + $lacos ['informatica'] ['neto'] ['bd'] ['nota2'])/2 ;

echo $media;


?>




</body>
</html>