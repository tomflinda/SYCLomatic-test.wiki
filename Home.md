Run E2E testcase demo case:
```
source ~/intel/oneapi/setvars.sh
source /path/to/SYCLomatic_install_release/setvars.sh
#Check out a pull request with git if needed
#git fetch origin pull/$ID/head:$BRANCHNAME
#git fetch upstream pull/$ID/head:$BRANCHNAME
CUDA_INCLUDE_PATH=~/lin/cuda-12.8/include/ python3 run_test.py --suite features --case asm_movmatrix --option option_cpu
CUDA_INCLUDE_PATH="\path\to\win\v12.0/include" python3 run_test.py --suite features --case asm_movmatrix --option option_cpu
python3 run_test.py -s features -c thrust-list -o option_cpu
```

