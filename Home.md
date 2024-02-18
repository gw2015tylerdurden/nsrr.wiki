```
Processing files:  62%|███████████████████████████████████████████████████████████████████████████████▎                                                 | 1631/2651 [16:38:09<10:24:13, 36.72s/it]
Wrote profile results to main.py.lprof
Timer unit: 1e-06 s

Total time: 59882.5 s
File: ~/workspace/nsrr/src/shhsdataload.py
Function: create_target_fs_dataset_h5 at line 115

Line #      Hits         Time  Per Hit   % Time  Line Contents
==============================================================
   115                                               @profile
   116                                               def create_target_fs_dataset_h5(self, channel_labels, target_fs=None, creation_filename='dataset.h5', debug_plots_interval=None):
   117         1          3.8      3.8      0.0          total_count = 0
   118         1          2.8      2.8      0.0          self.channel_labels = channel_labels
   119         1        175.2    175.2      0.0          self.annotation_counts = {label: 0 for label in self.annotation_labels}
   120                                           
   121         2    1822264.2 911132.1      0.0          with h5py.File(creation_filename, 'w') as hf:
   122         1         52.1     52.1      0.0              dtype_variable_length_float = h5py.special_dtype(vlen=np.dtype('float64')) # for save variable length signals in h5
   123                                           
   124         1        924.4    924.4      0.0              hf.create_dataset(f"channels", data=str(self.channel_labels))
   125         1        277.0    277.0      0.0              hf.create_dataset(f"target_fs", data=str(target_fs))
   126         1        278.6    278.6      0.0              hf.create_dataset(f"annotation_labels", data=str(self.annotation_labels))
   127                                           
   128      1632     668067.4    409.4      0.0              for edf_file, xml_file in tqdm(zip(self.edf_files, self.xml_files), total=len(self.edf_files), desc="Processing files"):
   129      1632 1113287013.8 682161.2      1.9                  has_edf_all_target_channnels, fs_channels, signals = self.__load_edf_file_target_channel(edf_file)
   130      1632       1540.6      0.9      0.0                  if has_edf_all_target_channnels is False:
   131                                                               continue
   132                                           
   133      1632 3850802799.4    2e+06      6.4                  signal_list, label_list = self.__preprocessing(xml_file, fs_channels, signals, target_fs, total_count, debug_plots_interval)
   134                                           
   135   1837849    2321381.3      1.3      0.0                  for (signal, label) in zip(signal_list, label_list):
   136   1836218    3176957.5      1.7      0.0                      dataset_name = f"shhs{total_count}"
   137   1836218        4e+10  19718.8     60.5                      hf.create_dataset(f"{dataset_name}/label", data=label)
   138   1836218        2e+10  10184.1     31.2                      hf.create_dataset(f"{dataset_name}/signal", data=signal, dtype=dtype_variable_length_float)
   139   1836217    2146836.0      1.2      0.0                      total_count += 1``
```

* 全部のh5ファイル（edfファイル）を開くことはできない
```
OSError: [Errno 24] Unable to open file (unable to open file: name = '~/workspace/nsrr/data/shhs2-202978.h5', errno = 24, error message = 'Too many open files', flags = 0, o_flags = 0)
```

```
(Pdb) inputs
tensor([[[ 0.8745,  0.8745,  0.8745,  ...,     nan,     nan,     nan],
         [-0.7221, -0.8229, -0.9740,  ...,  1.5444,  1.2590,  0.8896],
         [-0.8317, -0.9475, -1.1096,  ...,  1.4609,  1.4609,  1.4609],
         [-0.3839, -0.4289, -0.4851,  ...,  0.9210,  0.6735,  0.1898]],

        [[ 0.8745,  0.8745,  0.8745,  ...,     nan,     nan,     nan],
         [-0.7221, -0.8229, -0.9740,  ...,  1.5444,  1.2590,  0.8896],
         [-0.8317, -0.9475, -1.1096,  ...,  1.4609,  1.4609,  1.4609],
         [-0.3839, -0.4289, -0.4851,  ...,  0.9210,  0.6735,  0.1898]],

        [[ 0.8745,  0.8745,  0.8745,  ...,     nan,     nan,     nan],
         [-0.7221, -0.8229, -0.9740,  ...,  1.5444,  1.2590,  0.8896],
         [-0.8317, -0.9475, -1.1096,  ...,  1.4609,  1.4609,  1.4609],
         [-0.3839, -0.4289, -0.4851,  ...,  0.9210,  0.6735,  0.1898]],

        ...,

        [[ 0.8745,  0.8745,  0.8745,  ...,     nan,     nan,     nan],
         [-0.7221, -0.8229, -0.9740,  ...,  1.5444,  1.2590,  0.8896],
         [-0.8317, -0.9475, -1.1096,  ...,  1.4609,  1.4609,  1.4609],
         [-0.3839, -0.4289, -0.4851,  ...,  0.9210,  0.6735,  0.1898]],

        [[ 0.8745,  0.8745,  0.8745,  ...,     nan,     nan,     nan],
         [-0.7221, -0.8229, -0.9740,  ...,  1.5444,  1.2590,  0.8896],
         [-0.8317, -0.9475, -1.1096,  ...,  1.4609,  1.4609,  1.4609],
         [-0.3839, -0.4289, -0.4851,  ...,  0.9210,  0.6735,  0.1898]],

        [[ 0.8745,  0.8745,  0.8745,  ...,     nan,     nan,     nan],
         [-0.7221, -0.8229, -0.9740,  ...,  1.5444,  1.2590,  0.8896],
         [-0.8317, -0.9475, -1.1096,  ...,  1.4609,  1.4609,  1.4609],
         [-0.3839, -0.4289, -0.4851,  ...,  0.9210,  0.6735,  0.1898]]],
       dtype=torch.float64)
```
```
    def __getitem__(self, idx):
        file, dataset_name = self.dataset_keys[idx]

        original_data = [torch.tensor(s) for s in file[f"shhs1/signal"][:]]
        padding_data = pad_sequence(original_data, batch_first=True, padding_value=float('nan'))
```

channel_labels: ['SaO2', 'THOR RES', 'ABDO RES', 'AIRFLOW']
```
[WARN] sampling freq is not correct([1.0, 10.0, 10.0, 10.0]):nsrr/shhs/polysomnography/edfs/shhs2/shhs2-200873.edf:[1.0, 8.0, 8.0, 8.0]
Processing files:  13%|█████████████▋| 333/2651 [11:01<1:30:19,  2.34s/it]
[WARN] sampling freq is not correct([1.0, 10.0, 10.0, 10.0]):nsrr/shhs/polysomnography/edfs/shhs2/shhs2-200882.edf:[1.0, 8.0, 8.0, 8.0]
Processing files:  13%|█████████████▊
...
```

```
------------------------------------
[INFO] Total created data counts: 5679307
Wake: 1638320
Stage 1 sleep: 211957
Stage 2 sleep: 2320511
Stage 3 sleep: 672052
Stage 4 sleep: 43999
REM sleep: 792468
------------------------------------
[INFO] Total created data counts: 3037838
Wake: 1140601
Stage 1 sleep: 107006
Stage 2 sleep: 1096153
Stage 3 sleep: 288180
Stage 4 sleep: 12791
REM sleep: 393107
------------------------------------
```

* self.featuresの全部の平均を取っている、最後の層だけインプットしよう
```
    def aggregate_multi_layers(
            self,
            cam_per_target_layer: np.ndarray) -> np.ndarray:
        cam_per_target_layer = np.concatenate(cam_per_target_layer, axis=1)
        cam_per_target_layer = np.maximum(cam_per_target_layer, 0)
        result = np.mean(cam_per_target_layer, axis=1)
        return scale_cam_image(result)
```