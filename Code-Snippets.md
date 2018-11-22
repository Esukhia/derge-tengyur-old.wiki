### Checks the existence of `to_find` in any file in `in_path`

```
from pathlib import Path


def check_existence(in_path, string, left=5, right=5):
    vols = Path(in_path).glob('*.*')
    for vol in vols:
        content = vol.read_text().strip().split('\n')
        for num, line in enumerate(content):
            if string in line:
                l = num - left if num - left >= 0 else 0
                r = num + right if num + right < len(content) else len(content) - 1
                print(vol.name)
                print('\n'.join(content[l:r]))
                print()


if __name__ == '__main__':
    to_find = ''
    check_existence('derge-tengyur-tags', to_find)
```