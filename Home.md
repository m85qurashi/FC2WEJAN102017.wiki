Welcome to the FC2WEJAN102017 wiki!


php


$A = array (10,2,3,4,7,7,7,7);
$B = array (1,2,3,4,5,6,7,8);
$Found = false;

function InB ($fir, $sec) {
		for ($i =0; $isizeof($sec); $i++) {
			
			if ($fir == $sec[$i]) {
				$Found = true;
				return $Found;
				break;
			
			}
		}
	
};	


for ($g=0; $gsizeof($A); $g++) 
		{
	if (InB ($A[$g], $B) == false) {
		echo A is not a sunsidary of B;
		break;
	}
	
	

		}




	

