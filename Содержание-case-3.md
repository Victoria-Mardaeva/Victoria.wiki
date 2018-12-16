В цикле ******For****** .
``` haxe
for (int i = 0; i < size; i++)
{
    if (a[i] > 0)
        {
	    pol = a[i] + pol;
	    kolvo = kolvo + 1;
	}
}
printf("\nСреднее арифметическое всех положительных элементов = %.2f", pol / kolvo);
