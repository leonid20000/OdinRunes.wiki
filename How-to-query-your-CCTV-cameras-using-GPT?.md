With the latest integration of gpt-4o-mini in OdinRunes-1.5-SNAPSHOT, you can now dynamically include images in the context of your GPT chat. This feature is also useful for circumstances that require real-time image Q&A, such as CCTV monitoring.

### In This Demo

A custom script is written to fetch snapshots periodically from CCTV cameras and write them to local image files. These image files are then added to the context of the GPT interactions, providing real-time visual data alongside textual input.

![demo-vision-integration-1](https://github.com/user-attachments/assets/28442ac7-c4bf-4f1a-983f-8c7dade92679)


### Key Benefits

- **Dynamic Image Inclusion**: Periodically updated snapshots are included in the context without the need for manual uploads.
- **Flexibility**: Combined with custom scripts, this feature allows for maximum flexibility.
