<!-- AUTO-SYNCED FILE: DO NOT EDIT IN WIKI REPO -->
<!-- source: .github/workflows/native-abi-check.yml -->
<!-- source_commit: d836f94 -->
<!-- synced_at_utc: 2026-05-08T08:38:42Z -->

name: native-abi-check

on:
  workflow_call: {}
permissions:
  contents: read

jobs:
  abi-check:
    name: ABI symbol diff
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install build deps
        run: |
          sudo apt-get update -qq
          sudo apt-get install -y --no-install-recommends cmake gcc binutils ninja-build clang

      - name: Build native library
        run: |
          cmake --preset default -DCMAKE_BUILD_TYPE=Release
          cmake --build build/cmake-tools --target banana_native

      - name: ABI symbol diff
        run: bash scripts/check-native-abi-symbols.sh build/cmake-tools/libbanana_native.so

      - name: Run ABI version test
        run: |
          cmake --build build/cmake-tools --target banana_test_abi_version
          cd build/cmake-tools && ctest -R banana_test_abi_version --output-on-failure

